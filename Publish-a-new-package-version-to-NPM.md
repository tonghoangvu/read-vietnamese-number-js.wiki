Follow these steps:

- Checkout local `main` branch
- Increase package version
- Push commits and tags
- Trigger `publish-package` workflow

## Checkout local `main` branch

Checkout and make sure the local `main` branch has the latest code.

```bash
git checkout main
git pull
```

## Increase version

NPM does not allow publishing the same version multiple times.
So we need to increase to a new version when the package changes.

```bash
# The current version is 1.2.3
# Below are the new versions after running each command

# Increase major, minor, or patch number
npm version major # 2.0.0
npm version minor # 1.3.0
npm version patch # 1.2.4

# Specific a custom version
npm version 2.3.4 # 2.3.4
```

Learn more at https://docs.npmjs.com/cli/v10/commands/npm-version.

## Push commits and tags

After increasing the package version, NPM will create a new commit and tag.
We need to push them all before running the workflow to ensure the latest version will be used.

```bash
git push # Push commits
git push --tags # Push tags
```

## Trigger workflow

Trigger and wait the `publish-package` complete, and check if there are any errors. Verify the newest version available on NPM.

Need reviewer and wait time.

![image](https://github.com/tonghoangvu/read-vietnamese-number/assets/64119341/37aa27aa-8d14-48a5-bab5-8afe6862a5ef)

Update latest tag for current release.

Update later.