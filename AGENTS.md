# AGENTS.md — paytally

## Commands
- Unit & contract tests: `npm test`
- Start local server: `npm start`

## Invariants
- Never bill an unverified or conflicted row automatically; conflicts route to flagged human review.
- Every outbound invoice approval binds to the SHA-256 digest of the exact line items displayed.
