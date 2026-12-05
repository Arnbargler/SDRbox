# Agent instructions

## Workflow
- Read README.md, ROADMAP.md and the linked project documentation before editing. Inspect current code and git status; preserve unrelated local changes.
- Prefer small, understandable changes and existing dependencies; discuss major architecture changes before implementation.
- Diagnose before modifying. Distinguish measured results, assumptions, automated tests and real hardware validation.
- Run relevant existing tests and report failures or checks not performed. Update documentation when behaviour, requirements or next steps change.
- Keep ROADMAP.md current as a navigation and priority guide; avoid duplicating authoritative detailed documents.
- Never commit credentials, private keys, personal data, runtime databases or machine-specific secrets. These repositories are public.
- Ask before privileged operations, installing system packages, restarting live services, destructive actions or changing production configuration. Remote access is not blanket permission.
- Review diffs before commits; push only when authorized. Never force-push or discard user changes.

## Project-specific rules
- Read HANDOFF.md, ARCHITECTURE.md, DEVELOPMENT.md, RUNNING.md and HARDWARE.md.
- Preserve receive-only, spectrum-first design and independent USB, FFT, demodulation and playback workers. Do not resurrect sequential scanning without a new design decision.
- Preserve single-screen UI and trusted-LAN scope. Ask before using live SDR hardware or changing running services.
- Run python -m unittest discover -s tests; distinguish simulated checks from RF/audio field tests.
