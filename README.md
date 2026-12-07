# release-workflows

Reusable GitHub Actions workflows for releasing Python packages.

## auto_release.yml

On a push to master whose commit message contains `Ready for vX.Y` or `Ready for vX.Y.Z`, creates the tag `rel-X-YY[-Z]` and a GitHub release with that version's notes from the changelog (the lines below a `vX.Y[.Z]` line, up to the next empty line).

```yaml
on:
  push:
    branches: [master]

jobs:
  release:
    uses: matthewthe/release-workflows/.github/workflows/auto_release.yml@v1
    with:
      changelog: CHANGELOG  # optional, default CHANGELOG
    secrets:
      PAT: ${{ secrets.PAT }}  # not GITHUB_TOKEN, so the tag push triggers other workflows
```

## poetry_build.yml

Builds a Poetry package, attaches the wheel to the GitHub release of the pushed tag and uploads `dist/` as the artifact `dist`.

Publishing to PyPI stays in the calling repository: trusted publishing does not work from inside a reusable workflow.

```yaml
on:
  push:
    tags: ['rel-*']

jobs:
  build:
    uses: matthewthe/release-workflows/.github/workflows/poetry_build.yml@v1
    permissions:
      contents: write
    # with:
    #   python-version: '3.9'
    #   poetry-version: '1.8.3'

  publish:
    runs-on: ubuntu-latest
    needs: build
    permissions:
      id-token: write
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist
          path: dist/
      - uses: pypa/gh-action-pypi-publish@release/v1
```
