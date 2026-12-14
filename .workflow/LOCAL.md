# Local settings for this repo

<!-- kit-map (read by install.py; one "key: path" per line, paths from the repo root)
agent-file: CLAUDE.md
status: .workflow/STATUS.md
parking: .workflow/PARKING_LOT.md
moves: .workflow/MOVES.md
ledger: .workflow/LEDGER.md
-->

## Where things live

- Status: `.workflow/STATUS.md` (`claude-progress.txt` is the older log; leave it as it is)
- Tasks and commit log: `TODO.md` (unchanged; every docs commit still gets a row)
- Parking lot: `.workflow/PARKING_LOT.md`
- Moves log: `.workflow/MOVES.md`
- Ledger: `.workflow/LEDGER.md`

## Local exceptions

- `CLAUDE.md` is the canonical file; `AGENTS.md` already points to it.
- Design locks, brand review and `./run.sh check` before committing all still apply.
