# VoiceLabFX — orientation for AI coding assistants

Read this before touching anything. This repo has years of hand-managed
"versioning" via timestamped file copies instead of real git history (3
total commits as of 2026-08), which means the obvious file is usually
**not** the right one. Guessing wrong here is how the same bugs get
"fixed" over and over.

## What this is

A Gradio app that simulates realistic caller/environmental audio
degradation (phone, street noise, chopper radio, etc.) for broadcast
production — the "Voice Lab Initiative" for iHeartMedia Premiere Networks.
Audio stack: ffmpeg, pydub, librosa, scipy, numpy.

## The canonical file — read this twice

**`app_editor_full_ui.py` is the real, live application.** It is
byte-identical to `VoiceLabFX_HuggingFace/app.py`, which is what's
actually deployed to the public HuggingFace Space (see
`VoiceLabFX DEMO_INSTRUCTIONS.md`).

Root **`app.py` is a stale fork and is NOT what runs in production.** It's
2035 lines vs. `app_editor_full_ui.py`'s 2175 — it's missing fixes the
project's own changelogs (`CHANGE_LOG_BG_RANDOMIZATION.md`) confirm were
only ever applied to `app_editor_full_ui.py`. The two files do not import
from each other, so a fix landed in one has **zero effect** on the other.
Before believing "this was already fixed," check which file you're
actually looking at and which file is actually running.

`VoiceLabFX_Production/app.py` (668 lines) is a third, different thing —
a UI-less "core engine" module meant to be imported by
`VoiceLabFX_Production/app_simple.py`, not a Gradio app itself.

**When making a fix: edit `app_editor_full_ui.py`, then mirror the same
diff into `VoiceLabFX_HuggingFace/app.py`** (or copy the file over) so the
deployed Space stays in sync. Do not "fix" root `app.py` and assume it
propagates anywhere.

## Known gotchas (confirmed, not guesses)

- **Sample rate mismatch across forks**: `app.py` and
  `app_editor_full_ui.py` use `SR = 48000`. `app 2.py` and
  `app_augmented.py` use `SR = 16000`. Don't copy audio-handling code
  between forks without checking this.
- **Gradio version mismatch**: root and `VoiceLabFX_HuggingFace/` pin
  `gradio==4.20.0` (required — HF's own requirements.txt notes this is
  for Python 3.9 compatibility). `VoiceLabFX_Production/requirements.txt`
  pins `4.44.0`. These are not interchangeable environments.
- **Preset schema drift**: presets have moved through multiple formats
  (an orphaned `presets/*.json` folder → hardcoded in-code presets →
  the current external `presets.json`, "Schema 2"). `app_editor_full_ui.py`
  has a `flatten_schema2_preset()` converter — don't assume preset dict
  shape from memory, check this function.
- **The `versions/` safety net doesn't exist in this checkout**:
  `REVERT_BG_RANDOMIZATION.sh` references a `versions/` folder for
  rollback, but it's gitignored and not present here. Don't rely on it
  being available.
- **Real version control now exists (git) — use it.** The historical
  pattern here was: when a chat session gets slow, start fresh, paste the
  whole file, and demand a complete rewrite. That's how 10+ divergent
  full-file copies happened. Prefer small, targeted diffs and actual git
  commits over full-file regeneration.

## Files to never read into context (cruft, not documentation)

These have doc-like names but are raw exported AI chat transcripts, not
docs — reading them wastes enormous context for near-zero signal:
- `*.txt` files at root (e.g. `augment chat *.txt`, `claude code help fx
  engine *.txt`, `gpt chat fx engine *.txt`, `vs code *chat*.txt`) — up to
  554KB each.
- `Voice-Lab-Initiative-*.md` (262KB / 336KB / 636KB) — despite the
  official-sounding names, these are pasted chat Q&A dumps.
- `Minimal-phone-call-sim-fixes.md` (48KB) — same story.
- `Bojan email.pdf`, `server.log` (stale log from an abandoned
  Flask-backend architecture also represented by `ui_app.py`).

Superseded app variants — do not treat any of these as sources of truth,
and don't edit them expecting it to matter:
`app 2.py`, `app.py.backup.*`, `app_augmented.py`, `app_backup_good.py`,
`app_before_fix_20250929_062113.py`, `app_editor_full_ui_DEMO.py`
(identical dupe), `app_engineer_tabbed_ui.py` (identical dupe of a Sept-29
backup), `voice_lab_fx_improved.py`, `ui_app.py`, `bojan_ui.py`,
`old fx app.py`, `old apps/`.

Other: `presets.json.broken_backup`, the orphaned `presets/` folder
(old schema, unused by current code). Root/`outputs/*.wav` and
`VoiceLabFX_Production.tar.gz` are Git-LFS pointer stubs (~130 bytes) —
don't try to read or process them as real audio.

## If you're about to create another `app_*.py` variant or a new
`*_backup_*` file — stop. Make the change in `app_editor_full_ui.py`
directly and commit it. That habit is the reason this file exists.
