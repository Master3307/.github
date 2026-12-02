# Contributing

Thanks for wanting to help! Bug reports, ideas, translations, docs and code are all welcome.

By taking part you agree to follow the [code of conduct](CODE_OF_CONDUCT.md).

## Ways to help

- **Report a bug:** use the **Bug report** form under Issues. Clear steps to reproduce help the most.
- **Suggest a feature:** use the **Feature request** form. Describe the problem first, then your idea.
- **Translate:** if the README links to Weblate, translate there instead of editing files by hand.
- **Improve docs:** typos, unclear steps and missing examples are great first pull requests.
- **Write code:** see below.

Security problems are the exception: please report them **privately**, see the
[security policy](SECURITY.md).

## Before you write code

- **Small fixes** (typos, obvious bugs, a few lines): just open a pull request.
- **Bigger changes** (new features, changed behaviour, new dependencies, refactors): please open an
  issue first, so we can agree on the approach before you spend time on it. I may decline changes
  that don't fit the project, even good ones.
- Check that nobody is already working on it. Comment on the issue to say you're taking it.

## Making a change

1. Fork the repository and create a branch from the default branch.
2. Follow the setup steps in the project's README.
3. Keep the change focused: one fix or feature per pull request.
4. Match the existing code style and structure. Don't reformat files you didn't otherwise change.
5. Add or update tests when the project has them, and make sure they pass.
6. Update the README, docs or changelog if your change affects users.
7. Test it for real: run the app, the script or the page and check it does what you claim.

### Commit messages

Short [Conventional Commits](https://www.conventionalcommits.org/) style, in English:

```
type(scope): short summary in the imperative
```

Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `style`, `build`, `ci`, `chore`.
Example: `fix(export): keep curve times in GPX files`. Add a body only when the *why* isn't obvious.

### Pull requests

- Fill in the pull request template.
- Link the issue it fixes (`Closes #123`).
- Add screenshots or a short recording for visible changes.
- Be patient: reviews can take a few days. I may ask for changes; that's normal.

## AI-assisted contributions

Using AI tools is fine. You are still the author: read and understand every line, test it, and be
ready to explain it. Please mention in the pull request if a large part was generated.

## License

By contributing, you agree that your contribution is licensed under the same license as the
project (see its `LICENSE` file).
