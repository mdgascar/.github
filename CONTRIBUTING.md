# Contributing

Thanks for your interest in contributing to md.gascar! This guide applies to
every repository in the organization unless a repository provides its own.

## Ways to contribute

You do not need to write code to help. Pick what fits you:

- **Share an idea.** Is there something Malagasy developers keep rebuilding in every app? Open an
  issue and describe the need. A clear problem is worth more than a finished design.
- **Build a feature.** Take an open issue (look for `good first issue`), or propose a new module,
  option or check. Rules and data go in the `spec` repository first, then every port follows.
- **Add a language.** Each family has a spec with shared test vectors. A new port (Python, Go,
  Ruby, Java, C#, and more) is ready when it passes every vector and gives the same results and
  error codes as the others.
- **Add a framework.** Adapters turn the core into rules, casts, filters or helpers for a
  framework. Laravel and Symfony exist today; Django, Rails, Spring, Next.js, Filament or any
  stack you know are welcome.
- **Check the data.** Fix a name, a prefix, a place or a source, or review the Malagasy wording.
  Every value needs a published source, so link it in the issue.
- **Improve the docs.** Fix a typo, add a simple everyday example, or translate a page into
  French.
- **Test and report.** Try the libraries in a real project and tell us what broke or what was
  unclear.

Not sure where to start? Open an issue titled "I want to help" with what you know (a language, a
framework, Malagasy) and a maintainer will point you to a good first step.

## Ground rules

- Follow the [Code of Conduct](CODE_OF_CONDUCT.md).
- For anything bigger than a small fix, open an issue first to discuss the change.
- Never report security issues in public issues, see [SECURITY.md](SECURITY.md).

## Workflow

1. Fork the repository (or create a branch if you are a member).
2. Create a branch from `dev`: `git switch -c feat/short-description`.
3. Make focused commits using [Conventional Commits](https://www.conventionalcommits.org/):
   `feat: ...`, `fix: ...`, `docs: ...`, `chore: ...`, `refactor: ...`, `test: ...`.
4. Make sure CI passes locally where possible.
5. Open a pull request against `dev` and fill in the template.
6. A maintainer review is required. Pull requests are squash-merged.

## Branch protection

`main` is protected in every repository:

- changes land only through pull requests;
- at least one approving review (code owners) is required;
- status checks must pass and the branch must be up to date;
- force pushes and branch deletion are blocked.

## Reviews

- Keep pull requests small and focused.
- Respond to review comments, or explain why you disagree.
- New commits after approval dismiss stale approvals.
