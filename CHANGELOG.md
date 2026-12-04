# Changelog

<!-- markdownlint-disable MD024 -->

All notable changes to this project will be documented in this file.

The format is based on **[Keep a Changelog](https://keepachangelog.com/en/1.1.0/)**
and this project adheres to **[Semantic Versioning](https://semver.org/spec/v2.0.0.html)**.

---

## [Unreleased]

---

## [0.1.0] - 2026-12-04

---

## Notes on Versioning and Releases

- We use **SemVer**:
  - **MAJOR** - breaking changes
  - **MINOR** - backward-compatible features
  - **PATCH** - fixes, documentation, tests, tooling
- Versions are driven by git tags.
- Tag `vX.Y.Z` to release.

## Release Procedure (Required)

Follow these steps exactly when creating a new release.

### Task 1. Update release metadata (manual edits)

1.1. `CITATION.cff` - update `version` and `date-released`
1.2. `CHANGELOG.md` - add section, move unreleased entries, update links
1.3. `pyproject.toml` - update project version

### Task 2. Set Up and Validate

```shell
uvx cffconvert --validate
npx markdownlint-cli2 --fix
```

```shell
./sit.ps1

uvx gha-tools@latest autoupdate --version-strategy=specific --pin=all --write .github/workflows
uvx gha-tools@latest autoupdate --version-strategy=specific --pin=all --write ALL/.github/workflows
uvx gha-tools@latest autoupdate --version-strategy=specific --pin=all --write ALL-PY/.github/workflows
uvx gha-tools@latest autoupdate --version-strategy=specific --pin=all --write ALL-PY-SRC/.github/workflows
uvx gha-tools@latest autoupdate --version-strategy=specific --pin=all --write ALL-PY-SRC-PYPI/.github/workflows

uvx zizmor@latest --fix .github/
uvx zizmor@latest --fix ALL/.github/
uvx zizmor@latest --fix ALL-PY/.github/
uvx zizmor@latest --fix ALL-PY-SRC/.github/
uvx zizmor@latest --fix ALL-PY-SRC-PYPI/.github/
```

### Task 3. Git Add-Commit-Push, Then Tag

```shell
git add -A
git commit -m "Prep X.Y.Z"
git push -u origin main
```

Verify actions run on GitHub. After success:

```shell
git tag vX.Y.Z -m "X.Y.Z"
git push origin vX.Y.Z
```

### Task 4. Verify the Release and Zenodo archive

The release-on-tag workflow publishes a GitHub Release
for MAJOR and MINOR tags only (vX.Y.0).
PATCH tags (vX.Y.Z, Z > 0) stay as tags.

To verify:

```shell
gh release view vX.Y.Z  # confirm Release exists with notes + artifacts
gh run list --workflow=release-pypi.yml   # confirm the workflow succeeded
```

If Zenodo archiving is enabled, confirm that the release has a
version-specific DOI and is linked to the repository's concept DOI.
Record the DOI in CITATION.cff only when it has been assigned and verified.

```shell
uvx --from se-manifest-schema se-manifest check-version --require-tag
```

Confirms CITATION.cff version matches the pushed git tag.
Run this after `git push origin vX.Y.Z`; it will fail before that point.

## Only As Needed (delete a tag)

```shell
git tag -d vX.Y.Z
git push origin :refs/tags/vX.Y.Z
```

## Links

[Unreleased]: https://github.com/structural-explainability/se-pilot-identity-preservation-cryptographic-migration/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/structural-explainability/se-pilot-identity-preservation-cryptographic-migration/releases/tag/v0.1.0

<!-- markdownlint-enable MD024 -->
