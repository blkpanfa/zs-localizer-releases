# Working on Lucas's projects — report everything through devteam

**Applies to every AI session (Claude Code on any account, the Claude app, opencode, Codex, Hermes, a local model) working on any
repo in github.com/blkpanfa — Motif, Sidekick, ChromaDeck, GradientPlus, FlipBook, Matte-Maper, Hermes-Pocket, zs-localizer, devteam
and any new one.** devteam (`~/Documents/Code/devteam`, the `devteam` CLI) is the shared record: the phone app (Pocket), its
orchestrator and the other sessions only know what is recorded there or committed on master. Work that is not reported causes
duplicated rows and merge conflicts. (Lucas, 2026-12-06 / 12-08.)

**Before you start**
- Pull the repo's default branch. Check who is already on it: `devteam sessions`, `devteam roadmap <repo> list`, the open issues and
  PRs. If a session or devteam job already holds the row or the files, do not start it too — ask Lucas or message that orchestrator.
- Read the repo's own CLAUDE.md / AGENTS.md and its newest HANDOFF; its rules win where they are stricter.

**While you work**
- Record yourself: `devteam sessions set <name> --repo <repo> --title "…" --status working --branch <branch> --acct "<account>"
  --machine studio|imac|pc --model <model>`; update `--status` (waiting · handed-back · merged · stopped) as it changes.
- No decision stays only in a chat: write it into a committed doc on master (the HANDOFF entry, the repo's FOR-THE-PLANNER, the issue)
  before work depends on it.
- Roadmap rows live in the repo's `docs/QUEUE.md` (`N. **ID** — title · kind · size · status`, whole numbers only; a part of a job goes
  in its ID and title, e.g. `NEW-MAC-WEEK-A`). Change a row's status when its state changes, and commit it on master.

**When something lands**
- `devteam verdict merged --repo <repo> --ref "<row or PR>" --summary "…" --check "NAME|ok|detail" --merged "R… · <hash>"` (or
  `verdict rework`), then `devteam sessions set … --status merged`.
- Anything devteam's orchestrator must act on: `devteam orchestrator say "…" --project <repo>`, or an issue in blkpanfa/devteam.
- The shared checkouts (`~/Documents/Code/<repo>`) are not auto-pulled; after pushing master, say so in your report.

**The Mac is shared** (the Mac Studio): GPU work, a full test suite or an e2e run takes the heavy-run lock
`if mkdir ~/Documents/Code/.motif-heavy.lock; then …; rm -r ~/Documents/Code/.motif-heavy.lock; fi` — never remove a lock you did not
create; After Effects only through the lease in `~/Documents/Code/.ae-lease.json`; no `*_videotoolbox` encode until Lucas lifts the
ban; check `df -h` before large writes and delete nothing outside your own scratch without asking Lucas; never push to master
without the repo's merge checks, never force-push.

**No devteam CLI where you are** (another machine, a cloud or web session)? Open or comment an issue in blkpanfa/devteam saying what
you changed, where (repo, branch, commit) and what is next — devteam picks it up from there.
