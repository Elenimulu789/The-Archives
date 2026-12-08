# Weekly Development Update — The Archives

**Prepared:** December 8, 2026  
**Reported time:** Approximately 2 hours, matching the previous update

## Task breakdown

- **Issue #6 — Allow the same watchlist title across movies and shows:** approximately 1 hour
- **Issue #7 — Make watchlist storage failures recoverable:** approximately 1 hour

## Assigned issue updates

### Issue #6 — Allow the same watchlist title across movies and shows

**Issue:** [#6](https://github.com/Elenimulu789/The-Archives/issues/6)  
**Progress:** The implementation uses title and media type together to identify duplicates. A Movie and a Show can share a title, while same-type duplicates are rejected after normalizing capitalization and surrounding whitespace. The entries can be removed independently.  
**Key learning:** Media type is part of a watchlist item’s identity.  
**Additional information:** The related draft PR is [#9](https://github.com/Elenimulu789/The-Archives/pull/9). Its description reports lint, build, and simulated-DOM checks as passing. A real browser run with screenshot or recording evidence is still pending.

### Issue #7 — Make watchlist storage failures recoverable

**Issue:** [#7](https://github.com/Elenimulu789/The-Archives/issues/7)  
**Progress:** The implementation distinguishes invalid saved data from unavailable browser storage. It avoids overwriting unreadable data without confirmation, limits reset behavior to the watchlist storage key, and documents recovery in the README.  
**Key learning:** An empty watchlist and unreadable saved data need different recovery paths; failing safely should preserve the user’s data until they choose to clear it.  
**Additional information:** The related draft PR is [#8](https://github.com/Elenimulu789/The-Archives/pull/8). Its description reports lint, build, and simulated-DOM checks as passing. A real browser run with screenshot or recording evidence is still pending.

## Branch links

- [fix/watchlist-storage-recovery](https://github.com/Elenimulu789/The-Archives/tree/fix/watchlist-storage-recovery)
- [fix/watchlist-title-type](https://github.com/Elenimulu789/The-Archives/tree/fix/watchlist-title-type)
- Documentation update branch: [docs/weekly-development-update-2026-12-08](https://github.com/Elenimulu789/The-Archives/tree/docs/weekly-development-update-2026-12-08)

## Draft pull requests

### PR #8 — Recover safely from unreadable watchlist storage

**Link:** [Draft PR #8](https://github.com/Elenimulu789/The-Archives/pull/8)  
**Progress:** Preserves invalid data until the user confirms clearing it, distinguishes invalid data from unavailable storage, and documents recovery.  
**Key learning:** Storage failure should not appear as an ordinary empty list or silently overwrite the user’s saved state.  
**Additional information:** The issue-linked draft PR reports `npm run lint`, `npm run build`, and simulated-DOM checks as passing. Manual browser evidence remains pending.

### PR #9 — Allow same-title movies and shows in the watchlist

**Link:** [Draft PR #9](https://github.com/Elenimulu789/The-Archives/pull/9)  
**Progress:** Uses normalized title plus media type for duplicate checks and adds a manual QA procedure.  
**Key learning:** Movie and Show entries with the same title are distinct, while same-type duplicates should be rejected.  
**Additional information:** The issue-linked draft PR reports `npm run lint`, `npm run build`, and simulated-DOM checks as passing. Manual browser evidence remains pending.

## Wiki documentation check

No separate GitHub Wiki update is recorded. PR #8 adds recovery guidance to the repository README, and PR #9 adds manual checks to the repository QA checklist.

## Pull request review

This is a solo project, so I reviewed the two feature PR diffs as a source-level self-review rather than reviewing teammate PRs:

- **PR #8:** The patch separates invalid saved data from unavailable storage, pauses editing on either error, asks for confirmation before clearing invalid data, and removes only the watchlist key. I found the patch consistent with Issue #7’s acceptance criteria.
- **PR #9:** The patch compares both media type and a trimmed, lowercase title, which permits a Movie and Show with the same title while rejecting same-type duplicates. The added QA checklist covers persistence and independent removal. I found the patch consistent with Issue #6’s acceptance criteria.

The PR descriptions report simulated-DOM checks as passing. I did not rerun those checks for this update, and browser screenshots or recording evidence have not been added, so live-browser verification remains pending.

## Next steps

- Run the live site checks for both PRs in a browser.
- Capture and attach screenshots or a recording to the review evidence.
- Update the issues and PRs with the observed results before marking the work fully verified.
