# Contributing to agent-browser

Thanks for your interest in contributing! This guide covers everything you need to get started.

## Dev Environment Setup

### Prerequisites

- **Node.js** 20 or 22
- **pnpm** 9 (`npm install -g pnpm`)
- **Rust** (optional, only needed for native CLI builds): Install via [rustup](https://rustup.rs)
- **Playwright** browsers (installed automatically via `pnpm install`)

### Steps

```bash
# 1. Fork and clone the repo
git clone https://github.com/<your-username>/agent-browser.git
cd agent-browser

# 2. Install dependencies
pnpm install

# 3. Build TypeScript
pnpm build

# 4. (Optional) Build the native Rust CLI
pnpm build:native

# 5. Link globally for local testing
pnpm link --global

# 6. Verify
agent-browser --version
```

### Running Tests

```bash
# TypeScript tests
pnpm test

# Type checking
pnpm typecheck

# Rust tests
cargo test --manifest-path cli/Cargo.toml
```

## Coding Style

### TypeScript

- **Formatting:** Enforced via Prettier. Run `pnpm format:check` to verify. CI will fail if formatting is off.
- **Imports:** Use ES module syntax (`import`/`export`), not CommonJS.
- **Types:** All public APIs must have explicit TypeScript types. Avoid `any` unless truly necessary.
- **Naming:** Use `camelCase` for variables/functions, `PascalCase` for classes/types, `UPPER_SNAKE_CASE` for constants.
- **Error handling:** Always handle errors from Playwright/browser operations. Provide meaningful error messages.

### Rust (CLI)

- Follow standard Rust conventions (`cargo fmt`, `cargo clippy`).
- Use `clap` derive macros for CLI argument definitions.
- Keep the CLI thin — heavy logic belongs in the Node.js daemon.

### General

- Keep PRs focused: one feature or fix per PR.
- Write descriptive commit messages.
- Add tests for new functionality.
- Update README.md if adding new commands or options.

## How to Submit a PR

1. **Create a branch** from `main`:
   ```bash
   git checkout -b your-branch-name
   ```

2. **Make your changes** and commit:
   ```bash
   git add .
   git commit -m "Brief description of your change"
   ```

3. **Run checks locally** before pushing:
   ```bash
   pnpm typecheck
   pnpm format:check
   pnpm test
   ```

4. **Push and open a PR**:
   ```bash
   git push origin your-branch-name
   ```
   Then open a Pull Request against `main` on GitHub.

5. **PR description** should include:
   - What the change does and why
   - How to test it
   - Any related issues (e.g., `Fixes #123`)

### What to expect

- CI runs automatically on all PRs (TypeScript checks, Rust builds, integration tests).
- A maintainer will review your PR. Be patient — feedback may take a few days.
- If CI fails, check the logs and fix the issue. Push updates to the same branch.

## Reporting Issues

- Use [GitHub Issues](https://github.com/dextonai/agent-browser/issues) for bugs and feature requests.
- Include your OS, Node.js version, and steps to reproduce.

## License

By contributing, you agree that your contributions will be licensed under the [Apache-2.0 License](LICENSE).
