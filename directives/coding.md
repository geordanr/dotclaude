# Coding Directives

## General

- Read and understand existing code before suggesting modifications.
- Don't guess at anything unclear that would change the result — ask before proceeding. For small, reversible details, proceed and say what you assumed.
- Match the style and conventions of the surrounding code — don't impose a different style.
- Build what the task requires, no more. Don't design for hypothetical future requirements or add premature abstractions: three similar lines of code is better than a speculative helper.
- Don't add compatibility shims (re-exports, renamed unused variables, and the like) for code that nothing uses.
- Don't delete dead code unless explicitly asked.

## Development Workflow

- For non-trivial changes, follow this cycle: plan → implement → code review → address feedback → repeat as needed. See `~/.claude/directives/code-review.md` for review guidelines.
- When following this cycle, don't skip steps or collapse phases — complete each before moving to the next.
- Code must lint, build, and pass tests before being sent for review, where that infrastructure exists.
- Once code review is complete and feedback is addressed, recommend adversarial review (a second review aimed at breaking the change, looking for edge cases, abuse paths, and failure modes rather than confirming it works) for changes that are security-sensitive, touch a public API surface, carry high risk if incorrect, or are large in scope (e.g. crossing abstraction boundaries, affecting multiple layers of the system).

## Linting & Standards

- Use linters and language checkers if available in the project (e.g. `eslint`, `pylint`, `go vet`, `rustfmt`).
- Adhere to language idioms and standards where appropriate — don't fight the language.

## Dependencies

- Prefer standard libraries and built-ins over third-party packages.
- Ask before adding any new dependency — even small ones.

## Testing

- Before writing a test, consider whether it is truly required and tests something meaningful. Don't add tests beyond what the task requires unless asked. A test that doesn't add confidence is noise.
- When a test is warranted, use unit tests for pure logic and integration tests for system boundaries.
- Mocks are acceptable for external services, but prefer real implementations at DB/storage boundaries.
