# Contributing to TemuBaca

Thanks for your interest in TemuBaca! This is an early-stage, student-led project, and every contribution helps, whether it is a bug report, a docs fix, or a new feature.

## Ways to contribute

- **Report bugs**: open an issue with clear steps to reproduce.
- **Suggest ideas**: open an issue describing the problem you want solved.
- **Improve docs**: typo fixes and clearer setup instructions are very welcome.
- **Write code**: pick an issue labeled `good first issue` or `help wanted`, or ask in an issue before starting something big.

## Getting started

### Prerequisites

- [Bun](https://bun.sh)
- PostgreSQL
- A [Supabase](https://supabase.com) project (for authentication)
- An [Upstash Redis](https://upstash.com) database (for rate limiting)

### Setup

1. Fork the repository and clone your fork:
   ```bash
   git clone https://github.com/<your-username>/temubaca.git
   cd temubaca
   ```
2. Install dependencies:
   ```bash
   bun install
   ```
3. Copy the example environment file (if present) and fill in your own credentials. See the README for the full list of variables:
   ```bash
   cp .env.example .env
   ```
4. Set up the database following the README, then start the dev server:
   ```bash
   bun run dev
   ```

Check `package.json` for the exact scripts available.

## Development workflow

1. Create a branch from `master`:
   ```bash
   git checkout -b feat/short-description
   ```
   Suggested prefixes: `feat/`, `fix/`, `docs/`, `test/`, `chore/`.
2. Make your changes in small, focused commits.
3. Run the checks before pushing (see below).
4. Push your branch and open a pull request against `master`.

## Tests and checks

Please make sure these pass before opening a PR:

```bash
bun test              # unit and integration tests (Bun test runner with PGlite)
bunx playwright test  # end-to-end tests
```

If you add a feature or fix a bug, add or update tests that cover it. Also run the project's type check and lint scripts if they are defined in `package.json`.

## Code style

- Use TypeScript and keep types strict; avoid `any`.
- Validate external input with Zod.
- Keep database access through Drizzle ORM.
- Follow the existing file structure and naming conventions.
- Do not commit secrets, `.env` files, or personal data.

## Commit messages

Use short, descriptive messages. [Conventional Commits](https://www.conventionalcommits.org) are encouraged:

```
feat: add saved books pagination
fix: prevent duplicate listings on retry
docs: clarify Supabase setup
```

## Pull request checklist

- [ ] The PR has a clear title and description of what and why
- [ ] It links the related issue (e.g. `Closes #12`)
- [ ] Tests pass locally and new tests are added where relevant
- [ ] Docs are updated if behavior or setup changed
- [ ] The change is focused; unrelated changes go in a separate PR

## Review process

A maintainer will review your PR as soon as possible. We may ask for changes; this is a normal part of the process and not a judgment on you. Please be patient and respectful.

## Security

If you find a security vulnerability, please do not open a public issue. Contact the maintainer privately through the email on their GitHub profile instead.

## Code of conduct

Be kind and respectful. Harassment, discrimination, and personal attacks are not tolerated. Assume good intent and help newcomers learn.

## License

By contributing, you agree that your contributions will be licensed under the same license as this project.
