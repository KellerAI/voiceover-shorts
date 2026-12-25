# voiceover-shorts

- **Version:** 0.2.0
- **License:** [MIT License with No-Training Rider](LICENSE)

---

voiceover-shorts is a look-dev system for short vertical videos built off a voiceover:
20 styles (A-T), preflight gates, a calibrated critic, evals, feedback collection,
and the look-dev workflow that builds, gates, scores and revises renders.

## Support and privacy

For support, contact KellerAI at <https://kellerai.io/contact>.
KellerAI's privacy policy is available at <https://kellerai.io/privacy>.

The plugin runs locally and never collects extraneous conversation data (Anthropic Policy Section 1.E).
The look-dev workflow and critic evaluations use your Claude account. See [PRIVACY.md](PRIVACY.md)
for details on what Claude receives and what stays on your machine.

## Install

```bash
/plugin install voiceover-shorts --marketplace KellerAI/voiceover-shorts
```

From a shell the equivalent is `claude plugin install voiceover-shorts --marketplace KellerAI/voiceover-shorts`.
`claude plugin install --help` shows `--marketplace <source>` taking `owner/repo`, a git or https URL, or a path, with a bare plugin name as the argument.

## Layout

| Path | Purpose |
| --- | --- |
| `styles/` | The 20 style definitions (A-T) and the `styles.json` registry |
| `preflight/` | Gate modules with a `check(...)` API and a `--json` CLI (see below) |
| `evidence/` | Evidence capture and binding for renders and checks |
| `critic/` | The calibrated critic rubric |
| `evals/` | Evals for preflight gates and the critic |
| `feedback/` | Feedback collection and the calibration set |
| `review/` | Review page tooling |
| `kit/` | Shared kit: end card, SFX bus, sandbox profile, brand assets, fonts, vendored GSAP |
| `scripts/` | `pick_cut.py` (cut selection) and `slot_guard.py` (render-slot check) |
| `workflows/` | The look-dev workflow (`lookdev.js`) |
| `skills/` | The skill that drives the workflow |
| `tests/` | pytest suites; each test file sets its own `sys.path` |

Each `preflight/` gate exposes `check(...)` returning name, passed, findings, and metrics.
Its `--json` CLI exits 0 on pass, 1 on fail, and 2 on a usage or IO error.

## Configuration

The look-dev workflow and the slot guard take their locations from arguments and environment variables.

| Variable | Used by | Meaning |
| --- | --- | --- |
| `SHORTS_STUDIO_DIR` | `workflows/lookdev.js` (as `args.studioRoot`), `feedback/feedback.py`, `evals/eval_critic.py`, `critic/rubric.md` | The studio directory that holds look-dev and critic data: the feedback file at `_kit/lookdev/share/Review/Shorts-Feedback.md`, the registry's `lookdev_root`, and the optional reference reel at `_kit/lookdev/inputs/references/`. Required, no default; unset fails closed. |
| `SHORTS_SLOT_PATH` | `scripts/slot_guard.py` | Path of the render-slot JSON file. No default. Unset or empty means no slot is held, so real renders and render tests skip. The file is only read, never written. |
| `SHORTS_RENDER_SLOT` | `scripts/slot_guard.py` | Holder name to match against the slot file when `--holder` is not given. Unset means not held. |

`SHORTS_STUDIO_DIR` fails closed: `feedback.py` exits 2 when a command needs it and it is unset
(`feedback/feedback.py:117-132`), and `eval_critic.py` raises an error (`evals/eval_critic.py:167`).

The Workflow runtime gives the script no environment, so the caller passes resolved paths as arguments.
`workflows/lookdev.js:200-207` requires all three and throws when any is missing:

- `pluginRoot`: the plugin directory, `${CLAUDE_PLUGIN_ROOT}`.
- `studioRoot`: the value of `SHORTS_STUDIO_DIR`.
- `outRoot`: an absolute output directory outside the plugin, such as `${CLAUDE_PLUGIN_DATA}/lookdev-v2`.

User ratings and calibration live under `${CLAUDE_PLUGIN_DATA}/feedback/` (`ratings.jsonl`, append-only, and `calibration.json`).
The first write there copies in the shipped `feedback/` files, which are read-only seeds (`feedback/feedback.py:203-219`).
Writes (`collect`, `seed`, `ingest`) fail closed with exit 2 when `CLAUDE_PLUGIN_DATA` is unset and no `--store` or `--out` is given, and they refuse any target inside the plugin root (`feedback/feedback.py:165-184`).
Pass `--store PATH` (and `--out PATH` for `ingest`) to `feedback.py` to keep them elsewhere.
Reads use the user file when it exists, else the shipped seed.

## What it runs, sends and fetches

This section lists the external processes, network paths and write locations the plugin uses.

| Item | What happens |
| --- | --- |
| ffmpeg, ffprobe | Run as subprocesses by `preflight/dead_frames.py`, `preflight/loudness.py`, `preflight/endcard.py`, `evidence/evidence.py`, `scripts/pick_cut.py`, `kit/sfx_bus.py`, `evals/eval_critic.py` and `styles/*/build.py`, and by the agents `workflows/lookdev.js` starts. You install them; they must be on `PATH`. |
| node | Run unsandboxed as a subprocess by `preflight/legibility.py` (the hyperframes bundler) and by `styles/A/build.py` and `styles/B/build.py` (end-card timing from `kit/endcard.js`). You install it; it must be on `PATH`. |
| HyperFrames render | `npx hyperframes@0.8.183 render` runs under `sandbox-exec -f kit/offline.sb` with `npm_config_offline=true` (`workflows/lookdev.js`, and `styles/A`, `B`, `C` and `K` `build.py` with `--render`). The other styles' `build.py` only print that command for you to run. The profile denies all outbound network except localhost, so a render never fetches from registry.npmjs.org. The package must already be in the npx cache: run `npx hyperframes@0.8.183 --help` once outside the sandbox, which downloads it from the npm registry. |
| Legibility preflight | `preflight/legibility.py` serves the page on 127.0.0.1 and loads it in headless Chrome through the `agent-browser` CLI, with `--allowed-domains 127.0.0.1,localhost` so requests to other hosts are blocked. You install `agent-browser` (`npm install -g agent-browser@0.38.1 && agent-browser install`); `agent-browser install` downloads Chrome from Google's Chrome for Testing. agent-browser keeps its own state under `~/.agent-browser`. |
| Claude subagents | `workflows/lookdev.js` calls `agent()` to build, gate and critique renders. These calls run through your own Claude session and account. |
| Critic eval | `evals/eval_critic.py` runs `claude -p` as a subprocess, which uses your own Claude account. |
| Credentials | None. The plugin reads no API keys or tokens. |
| Telemetry | None. See `PRIVACY.md`. |
| Writes | Feedback goes under `${CLAUDE_PLUGIN_DATA}/feedback/`; renders go to the `outRoot` you pass, such as `${CLAUDE_PLUGIN_DATA}/lookdev-v2`. Both refuse targets inside the plugin root. The command-line tools write only where you point them: `scripts/pick_cut.py` to its `--out-wav`, `--out-words` and `--out-txt` paths (never overwriting), `evidence/evidence.py`, `evals/eval_critic.py` and `styles/*/build.py` to `--out`, `--render` to its mp4 (`styles/A/build.py` writes `styleA.mp4` and `render.log` in `--out`; B, C and K write the mp4 to the `--render` path, B writes `render.log` in `--out`, and C and K write `<name>.render.log` next to the mp4), `review/build_review_page.py` to its `--out` page, and `kit/sfx_bus.py` to `--out-dir`. |
| Vendored GSAP | `kit/vendor/gsap.js` (readable source) and `kit/vendor/gsap.min.js`, gsap@3.14.2, unmodified from the npm package (<https://www.npmjs.com/package/gsap/v/3.14.2>). See `NOTICE`. |

## Plugin components

The plugin ships one skill, `skills/shorts-studio/`, which triggers on intent and drives the workflow.

| Component | Included | Reason |
| --- | --- | --- |
| Skills | Yes | `shorts-studio` runs the cut, the look-dev workflow and feedback collection. |
| Agents | No | The workflow and the eval script run the critic; a separate agent would duplicate it. |
| Commands | No | The skill triggers on intent. |
| Hooks | No | Preflight checks are explicit pipeline steps, not tool-event hooks. [OpenAI's plugin directory](https://developers.openai.com/codex/submit-plugins) also rejects packages with lifecycle hooks. |
| `bin/` | No | It would block claude.ai and Cowork installs ([manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference.md)). |
| MCP servers | No | None needed. |

## Narration input

This plugin does not generate voice.
It needs a WAV plus a matching `<name>.words.json` (schema: `tests/fixtures/r2-15s.words.json`).
A separate, optional plugin, `voiceover-shorts-tts`, can produce both from text through a third-party text-to-speech API.
It lives on this repository's `tts-addon` branch and is not part of this plugin.

## Evals

The `evals/` directory holds four skill eval cases. Run them without publishing:

```bash
claude plugin eval . --judge-model sonnet --threshold 0.82 --no-publish
```

LLM-judged graders use a 2-of-3 vote, and 0.82 tolerates one judge flake per case while still failing any case where a grader fails every run.

| Case | Checks |
| --- | --- |
| `01-style-pick-ui-publish` | Style pick for a UI piece, the font-clearance publish filter and fallback |
| `02-look-cut-from-words` | Cut selection from word timings and the look-mode workflow args |
| `03-endcard-data-timing` | End-card start and root `data-duration` derived from the narration |
| `04-no-fire-press-blurb` | The skill does not fire for an unrelated press blurb |

Results go to `evals/results/`, which `.gitignore` excludes.
`evals/eval_critic.py` separately scores the critic against the calibration set in `feedback/calibration.json`.

## License

KellerAI distributes this plugin under the [MIT License with No-Training Rider](LICENSE).
The rider prohibits using the software, source code or documentation as training data for AI or ML models.
Everything else MIT allows stays permitted, including running the plugin with AI agents and evaluating it.
KellerAI's [NOTICE](NOTICE) lists third-party components and their separate licenses.

## Third-party components

GSAP is vendored at `kit/vendor/gsap.min.js` and redistributed unmodified under the
GSAP Standard License, with its license header kept intact.
The bundled fonts keep their own licenses.
`NOTICE` lists every third-party component, its copyright and its license.

## Fonts

Builds use only bundled open-licensed fonts:
Virgil and Lilita One (OFL 1.1) and Comic Shanns (MIT, see `kit/fonts/LICENSE-ComicShanns.txt`).
Unlicensed fonts (Comic Sans, Marker Felt, Chalkduster, SF Pro, SF Mono) are swapped out.
The registry blocks publishing for uncleared fonts.
