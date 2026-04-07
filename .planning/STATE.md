# PAN-510: Mission Control specialist sections: add transcript/terminal view toggle

## Status: Complete

## Current Phase
All checks passed — ready for merge

## Completed Work
- [x] sync.ts pre-existing bug fix (commit: 264b4220)
- [x] feature-pan-489-gi2: Added viewMode state + Transcript/Terminal toggle to AgentSection header (commit: d663b7d4)
- [x] feature-pan-489-0d8: Conditional XTerminal/transcript rendering based on viewMode (commit: d663b7d4)

## Remaining Work
(none)

## Key Decisions
- Reuse existing `viewToggle`/`viewToggleBtn`/`viewToggleBtnActive` CSS classes from `mission-control.module.css` (already defined for ConversationPanel)
- Default to `'transcript'` view so completed sections (no tmuxSession) are unchanged
- Use conditional rendering (not CSS visibility) for XTerminal — xterm.js crashes with visibility:hidden
- The toggle only appears when `section.tmuxSession` is present (specialist is running)

## Specialist Feedback
- **[2026-04-07T19:03Z] review-agent → CHANGES-REQUESTED** — `.planning/feedback/001-review-agent-changes-requested.md`
- **[2026-04-07] review-agent → PASSED** — all blocking issues resolved, tests passed
