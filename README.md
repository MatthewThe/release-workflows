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

Outputs: `version` (e.g. `0.8.0`) and `tag` (e.g. `rel-0-08-0`), for jobs that run after the release (`needs: release`); those jobs are skipped when nothing was released.

### Setting up the PAT secret

The release has to be created with a personal access token (PAT): a tag pushed with the default `GITHUB_TOKEN` does not start other workflows, such as the one that publishes on `rel-*` tags.

1. Create a fine-grained token at GitHub → Settings → Developer settings → Personal access tokens → [Fine-grained tokens](https://github.com/settings/personal-access-tokens/new):
   - Resource owner: the owner of the package repository (e.g. the organization).
   - Repository access: only the package repositories that use this workflow.
   - Permissions: Repository permissions → Contents: Read and write (Metadata: Read-only is added automatically).
   - Expiration: the token stops working when it expires, and so do releases; note the date to renew it.

   If the organization requires approval of fine-grained tokens, an owner has to approve it before it works. A classic token with the `repo` scope works too, but gives access to all your repositories.
2. Store it as the secret `PAT` of each package repository: repository → Settings → Secrets and variables → Actions → New repository secret, or

   ```sh
   gh secret set PAT --repo <owner>/<package>
   ```

   (paste the token when asked). An organization secret named `PAT`, shared with those repositories, works as well.

When the token expires or is missing, the "Create GitHub Release" step fails with a 401 or 403 error; create a new token and update the secret.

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
    #   python-version: '3.11'
    #   poetry-version: '2.5.3'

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
