- Pull latest codes from master branch

```sh
git switch master
git pull
```

- Create new branch for release

```sh
git checkout -b release
```

- Bump up package version according to [SemVer](https://semver.org/)

```sh
# bump up major version
npm version major
# bump up minor version
npm version minor
# bump up patch version
npm version patch
```

- Push branch to GitHub

```sh
git push --set-upstream origin release
```

- Create PR and merge it on GitHub
- Pull latest codes from master branch

```sh
git switch master
git pull
```

- Publish to npm

```sh
npm publish
```

- [Publish Release](https://github.com/npm-update-package/npm-update-package/releases/new) on GitHub
  - Use [Auto-generate release notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes)
