# Project rules

This is a hackathon project, and judges will assess the code quality. Reasons and examples are in `CODE_QUALITY.md`.

## Scope
- Build only what was asked. No speculative features, options or abstractions.
- Get the main demo flow working end to end before polishing.
- Ask before adding a dependency. Prefer a few clear lines over a new package.

## Code
- Use full, specific names. Avoid `tmp`, `data` and abbreviations.
- Return early instead of nesting.
- Give each file one job, and keep logic out of UI components and route handlers.
- Write each rule or value once. Reuse existing code before adding new code.
- Split a function only when the piece makes sense on its own.
- Comment only to explain why. Never restate what the code does.
- Delete dead code, unused imports and debug prints. Never comment code out.

## Bugs
- Reproduce the bug and state its root cause before changing code.
- Fix it where the bad value starts, then check for the same mistake elsewhere.
- Add a test that fails without the fix.
- Never hide a problem with an empty `catch`, a fake default, an arbitrary delay, a silenced type or lint error, or a one-off special case.
- If a workaround is unavoidable, say so and get agreement first. Then label it with the real cause.

## Errors and efficiency
- Validate outside input where it enters. Don't add checks for cases that can't happen.
- Catch only errors the code can handle.
- No queries or API calls inside loops when one batched request would do.
- Otherwise choose the simple version, and measure before optimizing.

## Before calling work done
- Run the formatter, linter and tests, and report any failures.
- Reread the diff and remove anything the task didn't need.
- Update the README if setup or usage changed.
- Never commit secrets. Keep them in `.env`, which must be in `.gitignore`.
