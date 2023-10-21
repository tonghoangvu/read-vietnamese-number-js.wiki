How to publish a new package version to NPM?
Follow these steps:

- Checkout the main branch on local
- Increase package version
- Push commits and tags
- Trigger `publish-package` workflow

## Checkout main branch

First, we need to have the repository on local and

```bash
git checkout main
git pull
```

Make sure the main branch locally has the latest code.

## Increase version



## Push commits and tags

After increasing the package version, NPM will create a new commit and tag.
We need to push them all before running the workflow to ensure the latest version will be published.

```bash
git push # Push commits
git push --tags # Push tags
```

## Trigger workflow

