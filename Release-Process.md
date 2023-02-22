# Release process

## Development workflow

Production releases are bound to tags. As such, `main` should be treated as a staging branch:

- pull request into `main` with your changes
- merges into `main` will trigger preview deployments 

## Creating a production release

1. Checkout `main`, pull latest
2. On a new branch, bump the version number in `package.json`
3. PR release branch into `main`
4. Once merged, create and push a tag for the new release: `git tag vX.X.X && git push origin vX.X.X`

### Versioning guidelines

We will generally follow [SemVer](https://semver.org/) rules when assigning version numbers to releases. A bit of nuance is required here as we are versioning a self-contained application as opposed to something like an API for public consumption. 

> `MAJOR.MINOR.PATCH`

When making a release, increment the:

1. `MAJOR` version for significant milestones, significant redesigns, etc
2. `MINOR` version when adding features
3. `PATCH` version when fixing bugs

### Hotfix procedure

WIP