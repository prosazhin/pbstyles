# Contributing to pbstyles

## Report a bug or suggest a feature

Check the [open issues](https://github.com/prosazhin/pbstyles/issues) for the same topic, then use the [issue forms](https://github.com/prosazhin/pbstyles/issues/new/choose). Issues and pull requests are welcome in English or Russian.

Use the [private reporting form](https://github.com/prosazhin/pbstyles/security/advisories/new) for security vulnerabilities.

## Open a pull request

Fork the repository and create a branch from `main`. Run the following checks from the repository root.

```bash
npm ci
npm run lint
npm run build
```

Edit the source tokens in `tokens/` or the generator configuration. Run the build to regenerate `styles/` and review the resulting diff.

Open your pull request against `main`. Describe the change, how you verified it, and any related issue.
