# rubin_workflows

Workflows for GitHub Actions.

## Skipping PyPI uploads for unchanged weekly tags

`check_changes.yaml` reports whether a weekly tag should be uploaded to PyPI.
Its `skip` output is `'true'` when the tagged commit already has an earlier weekly tag, so the code has not changed since that weekly was uploaded.
It is also `'true'` when lsst-versions gives the commit the version of a release tag on that commit, because that release was uploaded when it was tagged.

Only use this workflow with packages whose version is determined by [lsst-versions](https://github.com/lsst/lsst_versions).
The checks rely on how lsst-versions derives a version from the tags on a commit.

The upload itself must stay in the calling workflow because PyPI trusted publishing does not support publishing from a reusable workflow.
A typical caller:

```yaml
jobs:
  check-changes:
    if: startsWith(github.ref, 'refs/tags/')
    uses: lsst/rubin_workflows/.github/workflows/check_changes.yaml@main

  pypi:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    needs: [build_and_test, check-changes]
    if: >-
      startsWith(github.ref, 'refs/tags/')
      && (! startsWith(github.ref, 'refs/tags/w.') || needs.check-changes.outputs.skip == 'false')
```

Release tags are always uploaded; only weekly tags consult `skip`.
