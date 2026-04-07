# PAN-510: Mission Control specialist sections: add transcript/terminal view toggle

## Status: In Progress

## Current Phase
Committing AgentSection toggle + conditional rendering (beads gi2 + 0d8)

## Completed Work
- [x] sync.ts pre-existing bug fix (commit: 264b4220)

## Remaining Work
- [ ] feature-pan-489-gi2: Add viewMode state and toggle to AgentSection header
- [ ] feature-pan-489-0d8: Render XTerminal or transcript based on viewMode in AgentSection

## Key Decisions
- Reuse existing `viewToggle`/`viewToggleBtn`/`viewToggleBtnActive` CSS classes from `mission-control.module.css` (already defined for ConversationPanel)
- Default to `'transcript'` view so completed sections (no tmuxSession) are unchanged
- Use conditional rendering (not CSS visibility) for XTerminal — xterm.js crashes with visibility:hidden
- The toggle only appears when `section.tmuxSession` is present (specialist is running)

## Specialist Feedback
(none yet)
