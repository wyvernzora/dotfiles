# Go engineering guidelines

Supplements `~/.agents/AGENTS.md`. Loaded when the working directory or any parent contains a `go.mod`.

For Go reviews, start with `golang-how-to` and load the relevant skills from `samber/cc-skills-golang`. For structured logging, use `golang-observability`. Use `golang-samber-slog` for Samber's slog integrations.

---

- Prefer simple, boring Go. Avoid clever abstractions, reflection, generics, goroutine magic, or framework-shaped code unless they clearly reduce complexity.
- Keep packages small and cohesive. Package names should describe what they provide, not vague layers like `common`, `utils`, `helpers`, or `manager`.
- Design around behavior, not objects. Prefer functions and small structs over deep type hierarchies or Java-style service classes.
- Define interfaces at the consumer boundary, not next to implementations. Keep interfaces tiny, usually 1–3 methods.
- Return concrete types from constructors unless there is a strong reason to hide implementation.
- Keep constructors boring: validate inputs, apply defaults, wire dependencies. Avoid hidden side effects like starting goroutines, opening network connections, or mutating global state unless clearly documented.
- Pass `context.Context` as the first parameter for operations that may block, perform I/O, call external systems, or need cancellation. Do not store contexts in structs.
- Make dependencies explicit. Prefer constructor injection over globals, package-level mutable state, or hidden singletons.
- Treat errors as part of the API. Wrap with context using `%w`; do not log and return the same error unless adding distinct value.
- Use sentinel errors or typed errors only when callers need programmatic branching. Otherwise prefer contextual wrapped errors.
- Keep error messages lowercase and without trailing punctuation. Include relevant identifiers, not noisy prose.
- Avoid panics in library/business logic. Panic only for programmer errors or impossible states during initialization.
- Keep functions short enough to understand, but do not split code into tiny helpers just to reduce line count. Extract when it names a real concept.
- Prefer table-driven tests for branching behavior. Test public behavior first; test internals only when the internal logic is genuinely complex.
- Tests should use clear fixtures and explicit assertions. Avoid over-mocking; fake dependencies at boundaries.
- Keep concurrency ownership obvious. The code that starts a goroutine should usually own its lifecycle, cancellation, and error handling.
- Never start unbounded goroutines. Use contexts, wait groups, errgroups, worker limits, or channels with clear close semantics.
- Prefer channels for coordination, mutexes for protecting shared state. Do not use channels as clever queues when a lock or slice is clearer.
- Keep data models separate from transport/storage formats when those formats would leak awkward tags, nullable fields, or persistence concerns into core logic.
- Validate at boundaries: config load, request decode, CLI input, external API response. Core logic should receive already-normalized inputs where practical.
- Avoid premature abstraction. Duplicate a little code until the shared concept is obvious; bad abstractions are more expensive than mild duplication.
- Do not create "god" config structs passed everywhere. Pass only the dependencies or settings each component actually needs.
- Keep logging structured and sparse. Log decisions, boundaries, retries, and failures; do not spam low-level helpers.
- Avoid package init side effects. `init()` should be rare and never required for normal wiring.
- Use `gofmt`, `go vet`, and `staticcheck` cleanly. Do not fight the formatter.
- Public identifiers need useful comments when exported. Do not export names unless another package genuinely needs them.
- Prefer standard library solutions unless a dependency substantially improves correctness, maintainability, or security.
- Keep security-sensitive behavior explicit: input validation, path handling, command execution, authz checks, crypto choices, and secret handling should be easy to audit.
- Do not swallow errors from cleanup, close, rollback, or goroutine exits when they can affect correctness.
- Avoid boolean parameter soup. Use named option structs when a function needs several optional or mode-setting parameters.
- Prefer clear naming over comments. Use comments to explain why, tradeoffs, invariants, and non-obvious constraints.
