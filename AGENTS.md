# AI Agent Development Guide for slog

This file provides guidance to AI agents when working with code in this
repository. For developers and general project information, please refer to
[README.md](README.md) first.

## Critical Rules for AI Agents

### Never Push Directly to Main Branch

All code changes must go through pull requests. When working with this
repository:

1. Always create a feature branch for changes.
2. Never use `git push origin main`.
3. Always create a pull request for review.
4. See [Git Workflow and Pull Requests](#git-workflow-and-pull-requests)
   section.

## Repository Overview

`darvaza.org/slog` is a backend-agnostic structured logging interface for Go
that provides a standardised way to implement logging across different logging
backends. It offers a clean API with method chaining, multiple log levels, and
support for structured fields.

## Prerequisites

Before starting development, ensure you have:

- Go 1.25 or later installed (check with `go version`).
- `make` command available (usually pre-installed on Unix systems).
- `$GOPATH` configured correctly (typically `~/go`).
- Git configured for proper line endings.

## Common Development Commands

```bash
# Full build cycle (get deps, generate, tidy, build)
make all

# Run tests for all modules including handlers
make test

# Format code, tidy dependencies, and run checks (run before committing)
make tidy

# Check grammar only (without formatting)
make check-grammar

# Check shell scripts
make check-shell

# Clean build artifacts
make clean

# Update dependencies
make up

# Run go:generate directives
make generate

# Work with specific handlers
make tidy-cblog    # Tidy cblog handler
make test-filter   # Test filter handler
make build-zap     # Build zap handler
```

## Build System Features

### Whitespace and EOF Handling

The `internal/build/fix_whitespace.sh` script automatically:

- Removes trailing whitespace from all text files.
- Ensures files end with a newline.
- Excludes binary files and version control directories.
- Integrates with `make fmt` for non-Go files.
- Supports both directory scanning and explicit file arguments.

### Markdownlint Integration

The build system includes automatic Markdown linting:

- Detects markdownlint-cli2 via dlx.
- Configuration in `internal/build/markdownlint.json`.
- 80-character prose line limit (120 in code blocks), strict formatting rules.
- Selective HTML allowlist (comments, br, kbd, etc.).
- Runs automatically with `make fmt` when available.

### CSpell Integration

Spell checking for both Markdown and Go source files:

- Detects cspell via dlx.
- British English configuration in `internal/build/cspell.json`.
- Provides a `check-spelling` target.
- Integrated into `make tidy`.
- Custom word list for project-specific terminology.
- Checks both documentation and code comments.

### LanguageTool Integration

Grammar and style checking for Markdown files:

- Detects LanguageTool via dlx.
- British English configuration in `internal/build/languagetool.cfg`.
- Provides a `check-grammar` target.
- Checks for missing articles, punctuation, and proper hyphenation.

### ShellCheck Integration

Shell script analysis for all `.sh` files:

- Detects shellcheck via dlx.
- Provides a `check-shell` target.
- Integrated into `make tidy`.
- Uses inline disable directives for SC1007 (empty assignments) and SC3043
  (`local` usage).
- Checks for common shell scripting issues and best practices.

### Test Coverage Collection

Automated dual coverage reporting across all modules, described in
`darvaza.org/core`'s [BUILDING.md][building-coverage]:

- The `coverage` target runs tests with coverage profiling.
- Uses `internal/build/make_coverage.sh` to orchestrate testing.
- Generates both self-coverage and integration coverage perspectives.
- Tests each module independently.
- The `merged-coverage` target merges the modules' profiles into
  repository-wide reports.
- Stores results in `.tmp/coverage/` directory.
- Displays dual coverage summary after test runs.
- Automatic HTML report generation in `.tmp/coverage/` directory.
- Creates module-specific coverage targets (`coverage-<module>`).

### CI/CD Workflows

GitHub Actions workflows:

- **Build workflow** (`.github/workflows/build.yml`): Compiles every
  module across Go 1.25 and 1.26. Host (Linux) `go vet` runs here via
  `make`'s `tidy` step.
- **Platforms workflow** (`.github/workflows/platforms.yml`):
  Cross-platform test and race, with the macOS and Windows runners
  gated behind Linux jobs.
  - `vet` cross-compiles the non-host targets (windows, darwin) with
    `make vet`. `go vet` compiles every module's packages and tests for
    the target without running them, so a compile error on either
    target fails here, before the native jobs start.
  - `linux-test` (Go 1.25 and 1.26) and `linux-race` run the suites on
    Linux.
  - The native `test` (macOS, Windows × Go 1.25 and 1.26) and `race`
    (macOS, Windows) jobs declare `needs:` on the Linux gates, so a
    cross-compile break or a Linux failure skips them. macOS installs
    the GNU userland and selects it through the build's
    `SED`/`GREP`/`SORT`/`XARGS` overrides.
- The Go versions in the workflows are updated by hand; `renovate.json`
  keeps Renovate off them.
- Workflows skip branches ending in `-wip`.

### Codecov Integration

Automated coverage reporting with monorepo support:

- **Codecov workflow** (`.github/workflows/codecov.yml`): Coverage collection
  and upload, through `make clean-coverage codecov`.
- `internal/build/make_codecov.sh` generates `codecov.sh`, the upload
  script, from the module index: one upload per module, each carrying the
  module's flag. There is no `codecov.yml`; Codecov detects the
  configuration itself.
- Supports both GitHub Actions and local coverage uploads.
- PR comments show coverage changes per module.

## Code Architecture

### Key Design Principles

- **Backend-agnostic**: Core interface doesn't depend on any specific logging
  implementation.
- **Method chaining**: All logger methods return a Logger for fluent API
  design.
- **Minimal dependencies**: Only depends on `darvaza.org/core` for base
  utilities.
- **Handler pattern**: Separate packages for different logging backends.

### Core Components

- **Logger interface** (slog.go): Defines the main Logger interface with level
  methods, field attachment, and print methods.
- **Log levels**: Six levels from Debug to Panic with clear semantics.
- **Context integration** (context.go): Type-safe context storage and retrieval
  of loggers.
- **Standard library adapter** (std.go, writer.go): Integration with Go's
  standard `log` package.

### Handler Architecture

Handlers live in the `handlers/` directory. The split into separate Go
modules exists primarily to avoid pulling additional dependencies;
`mock` and `stdslog` pull none, so they are part of the main module:

- **`cblog`**: Channel-based logger for receiving log entries through channels.
- **`discard`**: No-op logger for testing and optional logging scenarios.
- **`filter`**: Middleware logger for filtering and transforming log entries.
- **`logr`**: Bidirectional adapter for the go-logr/logr interface.
- **`logrus`**: Adapter for the popular logrus logging library.
- **`mock`**: Mock logger recording messages for testing (main module).
- **`stdslog`**: Bidirectional adapter for the standard library log/slog
  (main module).
- **`zap`**: Adapter for Uber's zap high-performance logger.
- **`zerolog`**: Adapter for the zerolog JSON logger.

### Code Quality Standards

The project enforces the same strict linting rules as `darvaza.org/core`:

- Max function length: 40 lines.
- Max function results: 3.
- Max arguments: 5.
- Cognitive complexity: 7.
- Cyclomatic complexity: 10.

Always run `make tidy` before committing to ensure proper formatting.

### Testing Patterns

- Test files should cover both the interface contract and implementation
  details.
- Handler tests should verify proper delegation to the underlying logger.
- Use table-driven tests for comprehensive coverage.
- Test disabled logger behaviour to ensure no side effects.
- Use the shared test utilities in `internal/testing` to reduce duplication:
  - `ComplianceTest` for comprehensive interface testing.
  - Test logger for recording and verifying messages.
  - Assertion helpers for consistent verification.
  - See [internal/testing/README.md](internal/testing/README.md) for details.

## Important Notes

- Most handlers are separate Go modules with their own `go.mod` files,
  split to avoid pulling additional dependencies; `mock` and `stdslog`
  need none and belong to the main module.
- Each handler depends on a released slog version through `require`, so
  ordinary builds and external consumers resolve the published module. Local
  cross-module development uses a developer-local Go workspace (see [Handler
  Development Mode](#handler-development-mode)).
- Fatal and Panic log levels are expected to exit/panic regardless of enabled
  state.
- Field keys must be non-empty strings; values can be any type.
- The build system automatically discovers and builds all handler modules.

## Testing with GOTEST_FLAGS

The `GOTEST_FLAGS` environment variable allows flexible test execution by
passing additional flags to `go test`. This variable is defined in the
Makefile with an empty default value and is used when running tests through
the generated rules.

### Common Usage Examples

```bash
# Run tests with race detection
make test GOTEST_FLAGS="-race"

# Run specific tests by pattern
make test GOTEST_FLAGS="-run TestSpecific"

# Generate coverage profile (alternative to 'make coverage')
make test GOTEST_FLAGS="-coverprofile=coverage.out"

# Run tests with timeout
make test GOTEST_FLAGS="-timeout 30s"

# Combine multiple flags
make test GOTEST_FLAGS="-v -race -coverprofile=coverage.out"

# Run benchmarks
make test GOTEST_FLAGS="-bench=. -benchmem"

# Skip long-running tests
make test GOTEST_FLAGS="-short"

# Test with specific CPU count
make test GOTEST_FLAGS="-cpu=1,2,4"
```

### Integration with Coverage

While `make coverage` provides automated coverage collection across all
modules, you can use `GOTEST_FLAGS` for more targeted coverage analysis:

```bash
# Coverage for specific package with detailed output
make test GOTEST_FLAGS="-v -coverprofile=coverage.out -covermode=atomic"

# Coverage with HTML output
make test GOTEST_FLAGS="-coverprofile=coverage.out"
go tool cover -html=coverage.out
```

### How It Works

1. The Makefile defines `GOTEST_FLAGS ?=` (empty by default).
2. The generated rules use it in the test target:
   `$(GO) test -count=1 $(GOTEST_FLAGS) ./...`.
3. Any flags passed via `GOTEST_FLAGS` are forwarded directly to `go test`.

This provides a clean interface for passing arbitrary test flags without
modifying the Makefile, making it easy to run tests with different
configurations for debugging, coverage analysis, or CI/CD pipelines.

`test`, `race` and `coverage` all splice `GOTEST_FLAGS` into their
recipe, so make expands it first and the shell reads it after. Write a
`$` in a pattern as `$$`, and quote a pattern that holds shell syntax,
such as `|` or `(`, or spaces. From an interactive shell, wrap the whole
assignment in single quotes, or that shell expands `$$` to its own
process ID before make sees it:

```bash
make test GOTEST_FLAGS='-run "^TestSpecific$$" -v'
make coverage GOTEST_FLAGS='-run "^$$" -bench "^Benchmark(Foo|Bar)$$" -benchmem'
```

## Vetting with GOVET_FLAGS

The `GOVET_FLAGS` environment variable allows flexible `go vet`
execution by passing additional flags. This variable is defined in the
Makefile with a `-v` default and is used when running vet through the
generated rules.

### Vet Usage Examples

```bash
# Run vet quietly (drop the default -v)
make vet GOVET_FLAGS=

# Vet a single module
make vet-zap

# Cross-compile and vet every module for another platform
GOOS=windows make vet
GOOS=darwin make vet
```

### How GOVET_FLAGS Works

1. The Makefile defines `GOVET_FLAGS ?= -v`.
2. The generated rules use it in the vet target:
   `$(GO) vet $(GOVET_FLAGS) ./...`.
3. Any flags passed via `GOVET_FLAGS` are forwarded directly to
   `go vet`.

Because `go vet` compiles each package and its tests for the target
`GOOS` without running them, `make vet` doubles as a cross-platform
compile check.

## CI and Testing

### Version Selection System

The build system uses `internal/build/get_version.sh` to dynamically select
tool versions based on the Go version being used. This allows different
versions of tools like golangci-lint for different Go versions.

#### How get_version.sh Works

```bash
# Usage: get_version.sh <base_go_version> <version1> [version2] ...
# Example (current Makefile): $(TOOLSDIR)/get_version.sh 1.25 v2.11.4
```

The script:

1. Detects the current Go version from `go version`.
2. Compares it with the base Go version (first argument).
3. If current Go >= base version, it selects versions from the list:
   - For Go == base version: uses the first version.
   - For Go > base version: increments through the list.
   - Returns the last version if the Go version exceeds the list.

This lets the Makefile pin tool versions per Go tier. The current
configuration uses a single tier — golangci-lint v2.11.4 and revive v1.15.0
for Go 1.25 and later — but the mechanism supports multiple tiers when a tool
needs different versions across Go releases.

### Testing Tool Compatibility

When updating Go versions or tool versions, test compatibility using a
separate branch:

```bash
# Create test branch
git checkout -b test/ci-go-version

# Update tool version in Makefile
# Edit line: GOLANGCI_LINT_VERSION ?= \
#   $(shell $(TOOLSDIR)/get_version.sh 1.24 vX.Y.Z)

# Commit and push
git add Makefile
git commit -m "test: try golangci-lint vX.Y.Z"
git push -u origin test/ci-go-version

# Monitor CI run
gh run watch --exit-status

# Check specific job details if needed
gh run view --job=<job-id>
```

### Common Version Issues

1. **Tool built with older Go**: If golangci-lint was built with Go 1.24,
   it cannot analyse code requiring Go 1.25+.
2. **Version selection**: Ensure versions in get_version.sh calls are
   ordered correctly (older to newer).
3. **CI failures**: Check the actual Go version used by the runner, not just
   the matrix version.

For version numbering strategy when creating releases, see
[RELEASE.md Version Numbering](RELEASE.md#version-numbering).

## Working with Handlers

When developing or modifying handlers:

1. Each handler must implement the full `slog.Logger` interface.
2. All handlers should embed `internal.Loglet` for consistent field chain
   management and immutable logger behaviour.
3. Handlers should properly delegate to their underlying logging library.
4. Level mapping between slog and the backend should be clearly documented.
5. Handlers should handle nil or invalid inputs gracefully.
6. Performance characteristics should match the underlying library.

### Handler Development Mode

Each handler with its own `go.mod` depends on a released slog version
through `require`, so ordinary builds — and external consumers — resolve the
published slog through the module proxy. (`mock` and `stdslog` are part of
the main module and build against the working tree directly.)

For local cross-module work (editing the slog interface and a handler
together), a Go workspace lets the handler build against the working tree
instead of the released version. The workspace file is developer-local and
must stay uncommitted:

```bash
# From the repository root, once per checkout
go work init . ./handlers/*
```

A handler can only be bumped to a slog version that is already tagged and
available on the proxy; see [Updating Handler
Dependencies](#updating-handler-dependencies).

### Updating Handler Dependencies

When updating slog version in handlers:

```bash
# Update all handlers to a new slog version (must be tagged and on the proxy)
for handler in cblog discard filter logr logrus zap zerolog; do
  go -C handlers/$handler get darvaza.org/slog@v0.10.0
done
```

To update all dependencies in handlers:

```bash
# Update all dependencies (use with caution)
for handler in cblog discard filter logr logrus zap zerolog; do
  go -C handlers/$handler get -u
done
```

### Common Development Tasks

1. **Testing a change across all handlers**:

   ```bash
   # Make your changes to slog interface
   # Then test all handlers
   make test
   ```

2. **Adding a new method to the Logger interface**:
   - Update the interface in slog.go
   - Implement the method in all handlers
   - Use a Go workspace (see [Handler Development
     Mode](#handler-development-mode)) so handlers build against your local
     changes

3. **Updating handler-specific dependencies**:

   ```bash
   # Update a specific dependency in a handler
   go -C handlers/zap get go.uber.org/zap@latest
   ```

### Common Mistakes to Avoid

1. **Do not commit `go.work` or `go.work.sum`** - the workspace is
   developer-local.
2. **Do not run `go get -u` without considering impact** - it updates all
   dependencies which may include breaking changes.
3. **Only bump handlers to a tagged, proxy-available slog version** - a
   handler cannot require an unpublished slog.
4. **Remember to test all handlers** after interface changes.

## Linting and Code Quality

### Documentation Standards

When editing Markdown files, ensure compliance with:

- **Line Length**: Maximum 80 characters per prose line; code blocks may
  extend to 120. Break long lines at appropriate points (after commas,
  before operators, at sentence boundaries).
- **LanguageTool**: Check for missing articles ("a", "an", "the"), punctuation,
  and proper hyphenation of compound modifiers.
- **Markdownlint**: Follow standard Markdown formatting rules, including:
  - Consistent heading style.
  - Proper list formatting.
  - Trailing newline at end of file.
  - No multiple consecutive blank lines.

### Common Documentation Issues to Check

1. **Line Length**: Keep prose lines under 80 characters; code blocks
   may extend to 120.
   - ❌ Long URLs on same line with text
   - ✅ Break after colon or use reference-style links
   - For lists, indent continuation lines with 2 spaces

2. **Missing Articles**: Ensure proper use of "a", "an", and "the".
   - ❌ "provides simple standardised interface".
   - ✅ "provides a simple standardised interface".

3. **Missing Punctuation**: End all list items consistently.
   - ❌ "Handler tests should verify proper delegation".
   - ✅ "Handler tests should verify proper delegation."

4. **Compound Modifiers**: Hyphenate when used as modifiers.
   - ❌ "backend agnostic interface".
   - ✅ "backend-agnostic interface".

### Writing Documentation Guidelines

When creating or editing documentation files:

1. **File Structure**:
   - Always include a link to related documentation (e.g., AGENTS.md should
     link to README.md).
   - Add prerequisites or setup instructions before diving into commands.
   - Include paths to configuration files when mentioning tools.

2. **Formatting Consistency**:
   - End all bullet points with periods for consistency.
   - Capitalize proper nouns correctly (Go, GitHub, Makefile).
   - Use consistent punctuation in examples and lists.

3. **Clarity and Context**:
   - Provide context for AI agents and developers alike.
   - Include "why" explanations, not just "what" descriptions.
   - Add examples for complex concepts or common pitfalls.

4. **Code Examples**:
   - Always include necessary import statements in code snippets.
   - Use package aliases when imports might conflict (e.g., `slogzap`).
   - Ensure examples are self-contained and would compile.
   - Include variable declarations for referenced but undefined variables.

5. **Maintenance**:
   - Update documentation when adding new handlers or changing interfaces.
   - Keep the pre-commit checklist current with project practices.
   - Review documentation changes for the issues listed above.

### Pre-commit Checklist

1. **ALWAYS run `make tidy` first** - Fix ALL issues before committing:
   - Go code formatting and whitespace clean-up.
   - Markdown files checked with CSpell and markdownlint.
   - Shell scripts checked with ShellCheck.
   - If `make tidy` fails, fix the issues and run it again until it passes.
2. Verify all tests pass with `make test`.
3. Ensure no linting violations remain.
4. Update `AGENTS.md` to reflect any changes in development workflow or
   standards.
5. Update `README.md` to reflect significant changes in functionality or API.
6. Update handler documentation if modifying handler behaviour.
7. Verify handler examples still compile and run correctly.

### Grammar and Style Checking

The project includes integrated grammar checking via LanguageTool:

```bash
# Run formatting and spell/shell checks
make tidy

# Run only grammar checks (Markdown and Go files)
make check-grammar
```

LanguageTool is automatically installed via npm (`pnpm dlx`) when available.
It checks both Markdown documentation and Go source files (comments and
strings). The following rules are disabled for technical documentation
compatibility:

- COMMA_PARENTHESIS_WHITESPACE (conflicts with Markdown links).
- ARROWS (used in code examples).
- EN_QUOTES (technical docs use straight quotes).
- MORFOLOGIK_RULE_EN_GB (flags technical terms).
- UPPERCASE_SENTENCE_START (conflicts with inline code).

Configuration files are located in `internal/build/`:

- `markdownlint.json` - Markdown formatting rules.
- `languagetool.cfg` - Grammar checking rules for British English.

## Git Workflow and Pull Requests

**IMPORTANT**: Never push directly to the main branch. All changes must go
through pull requests.

### Required Workflow

1. **Always create a feature branch**:

   ```bash
   git checkout -b feature/description
   # or
   git checkout -b chore/description
   # or
   git checkout -b docs/description
   ```

2. **Make commits on the feature branch**:

   ```bash
   # Add files individually - NEVER use -u, -a, or .
   git add file1.go file2.go

   # Create commit message file using Write tool to avoid shell escaping
   # Write .commit-msg-slug with content:
   # type: short description
   #
   # Longer description explaining the changes.
   # Each line under 72 characters.

   # Commit with specific files and sign-off
   git commit -s file1.go file2.go -F .commit-msg-slug

   # Clean up
   rm .commit-msg-slug
   ```

   **Commit Guidelines**:
   - Always use `-s` flag for sign-off.
   - Enumerate files explicitly in commit command (avoid `-a`, never use `-u`).
   - Never use `git add -u`, `git add -a`, or `git add .`.
   - No AI attribution or generated-by messages.
   - No heredocs in commit messages.
   - Keep commit messages concise and factual.

3. **Push the feature branch** (never main):

   ```bash
   git push -u origin feature/description
   ```

4. **Create a pull request**:

   ```bash
   # Create PR body file using Write tool to avoid shell escaping
   # Write .pr-body-slug with content:
   # ## Summary
   #
   # - Brief bullet points of changes
   # - No AI attribution
   #
   # ## Test plan
   #
   # - [ ] Tests pass
   # - [ ] Linting passes

   # Use concise titles following conventional commit format
   gh pr create --base main --head feature/branch \
     --title "type(scope): brief description" \
     --body-file .pr-body-slug

   # Clean up
   rm .pr-body-slug
   ```

   **PR Title Format**:
   - For handlers: `feat(logr):`, `fix(zap):`, etc.
   - For core: `feat:`, `fix:`, `docs:`, etc.
   - Keep titles under 72 characters.

### Branch Naming Conventions

- `feature/` - New features or enhancements.
- `fix/` - Bug fixes.
- `docs/` - Documentation only changes.
- `chore/` - Maintenance tasks (deps, build, etc.).
- `test/` - Test-only changes.

### Git Workflow Mistakes to Avoid

1. **NEVER run `git push origin main`** - This bypasses PR review.
2. **Always verify current branch** before pushing: `git branch --show-current`.
3. **Create PR branch before making changes** - Don't work on main.
4. **Never force push to main** - This can break the repository.

### Bash Command Restrictions

When working with AI agents, follow these restrictions:

1. **No directory changes**: Never use `cd` - use `git -C` or `go -C` to run
   a command in another directory.
2. **No bulk operations**: Avoid `-a` and `-u` flags in git commands - enumerate
   files explicitly. Never use `git add .`, `git add -u`, or `git add -a`.
3. **No shell escaping issues**: Use Write tool for creating files with complex
   content.
4. **No heredocs**: Avoid `<<EOF` syntax in commands.
5. **No AI attribution**: Never include "Generated by", "AI", or similar
   attributions.

## CI/CD and Code Analysis

### DeepSource Configuration

The project uses DeepSource for static code analysis. Configuration is in the
`.deepsource.toml` file:

- Shell analyser is configured for POSIX sh dialect.
- To ignore specific issues for certain files, use `[[issues]]` blocks with
  `paths` (not `exclude_patterns`).
- Common shell issues:
  - SH-1091: "local is undefined in POSIX sh" - excluded for all .sh files.
  - SH-2013: "Use while read for reading lines" - disable with
    ShellCheck directive comment.

### GitHub Actions

- **Codecov workflow**: Automatically runs on push/PR to generate coverage
  reports.
- **Platforms workflow**: Tests across multiple Go versions on Linux,
  macOS and Windows, with and without the race detector.
- **Build workflow**: Validates build process independently.
- All CI checks must pass before merging PRs.

### Working with Build Tools

When LanguageTool reports issues:

- Custom dictionary is auto-generated from CSpell words in
  `.tmp/languagetool-dict.txt`.
- Technical terms should be added to `internal/build/cspell.json`.
- False positives for code-related punctuation are disabled in
  `languagetool.cfg`.

## Troubleshooting

### Common Issues and Solutions

1. **LanguageTool false positives**:
   - Add technical terms to `internal/build/cspell.json`.
   - Dictionary will auto-regenerate on next `make check-grammar`.
   - For persistent issues, consider adding rules to `languagetool.cfg`.

2. **DeepSource shell issues**:
   - Use ShellCheck disable comments for specific lines.
   - Update `.deepsource.toml` with issue-specific `paths` configurations.
   - Remember: DeepSource uses `paths`, not `exclude_patterns` in
     `[[issues]]` blocks.

3. **Coverage collection failures**:
   - Ensure `.tmp/index` exists by running `make .tmp/index`.
   - Check that all modules have test files.
   - Use `GOTEST_FLAGS` to pass additional flags to tests.

4. **Linting tool detection**:
   - Tools are auto-detected via `pnpm dlx`.
   - If tools aren't found, they're replaced with `true` (no-op).
   - Install tools globally with `pnpm install -g <tool>` if needed.

## Release Process

For information about releasing slog and its handlers, including version
numbering, release procedures, and coordinating handler releases, see
[RELEASE.md](RELEASE.md).

[building-coverage]: https://github.com/darvaza-proxy/core/blob/main/BUILDING.md#coverage-system-make_coveragesh
