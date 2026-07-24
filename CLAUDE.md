# rocinante-lab (public repo)

This repo is public and deliberately curated: a high-level architecture writeup for others rebuilding a similar home lab. No host-specific IPs, credentials, session notes, backlog, or scripts belong here.

- **Pull at the start of a session**: `git pull --rebase`.
- All actual working state (session notes, backlog, scripts, config snapshots, monitoring reports) lives in the private companion repo `rocinante-lab-ops`, checked out at `rocinante-handoff/` (gitignored here — it's its own git repo). See `rocinante-handoff/CLAUDE.md` for its sync rules.
- Only commit here when deliberately updating the public-facing docs (`README.md`, `docs/`), and re-review anything moved from the private repo for host-specific/sensitive detail first.
