## Code change

**Effective starting with version 0.17.**

The release process begins by creating a `release/<major>.<minor>` branch (for example, `release/0.17`). Each release branch may be deleted after the corresponding release series reaches end of life. For example, `release/0.17` may be deleted after 0.18 is released if the 0.17 series is no longer supported. Only members of the `oqs-release-managers` team can create or delete branches whose names match `release/**/*`.

Prepare the following changes and open a pull request against the corresponding release branch. All subsequent changes to release branches must go through pull requests. Each pull request requires at least one approving review from someone with write access other than the author. Stale approvals are dismissed when new reviewable commits are pushed. These requirements apply to release managers as well.

- Update the version components in the top-level `CMakeLists.txt`:
  - Set `OQS_VERSION_MAJOR`, `OQS_VERSION_MINOR`, `OQS_VERSION_PATCH`, and `OQS_VERSION_PRE_RELEASE` manually. `OQS_VERSION_TEXT` is assembled automatically from these components.
  - For the first release candidate, set `OQS_VERSION_PRE_RELEASE` to `"-rc1"`. Increment the number for subsequent candidates as needed. For the final release, set it to an empty string (`""`).
  - On `main`, keep `OQS_VERSION_PRE_RELEASE` set to `"-dev"` and use the version number of the next intended release.
- [Update `SOVERSION` in `src/CMakeLists.txt` if applicable](https://github.com/open-quantum-safe/liboqs/issues/1081).
- Update `RELEASE.md` to describe the changes since the previous final release. Use `git log <previous-release-tag>..<release-branch>` to inspect those commits; add `--oneline` for a compact view.
- Update `SECURITY.md` to reflect the support status of each release series.

After the pull request is merged, go to [Releases](https://github.com/open-quantum-safe/liboqs/releases) and draft a new release. Tag the merged release commit using the format `<major>.<minor>.<patch>[-<prerelease>]`, such as `0.17.0-rc1` or `0.17.0`. **Do not use a `v` prefix.** Ensure that the tag matches the version in `CMakeLists.txt`.

Use the contents of `RELEASE.md` at the tagged commit as the release notes. Mark release candidates as prereleases, then publish the release. Only members of the `oqs-release-managers` team can create tags. Tags cannot be updated or deleted while the tag rulesets are enforced.

For each subsequent release candidate and the final release, repeat the process: prepare the changes, merge a pull request into the release branch, and publish a new release with a new tag.

## Website updates

Create a pull request for the [OQS website](https://github.com/open-quantum-safe/www) updating the liboqs algorithm version in submodule (_include/liboqs), as well as the [version log](https://github.com/open-quantum-safe/www/blob/main/liboqs/index.md) and adding a news item to the [front page](https://github.com/open-quantum-safe/www/blob/main/index.md)

## Subprojects

### openssl (oqs-provider)

For subproject [`oqs-provider`](https://github.com/open-quantum-safe/oqs-provider), a specific [release-test](https://github.com/open-quantum-safe/oqs-provider/blob/main/scripts/release-test.sh) script should be run on a suitably powerful (many-core) machine: It enables _all_ algorithm combinations and tests those. This test will run automatically in CI once a release candidate is tagged. The CI workflow will run using the `liboqs` release candidate tag and `oqs-provider` branch (or tag) `<liboqs RC tag>-tracker`. If the latter does not exist, the `main` branch of `oqs-provider` will be used instead. For example, if the `liboqs` release candidate tag is `0.9.3-rc1`, the CI workflow will attempt to build `liboqs` from the tag `0.9.3-rc1` and `oqs-provider` from the branch (or tag) `0.9.3-rc1-tracker`. Before publishing the `liboqs` release candidate tag, it is recommended to create an appropriate `-tracker` branch, which can then be converted into an `oqs-provider` release candidate if so desired.

```bash
# example commands to run `oqs-provider`'s release tests in a non-CI environment
git clone https://github.com/open-quantum-safe/oqs-provider
cd oqs-provider
export LIBOQS_BRANCH="x.y.z-rc-branch"
export OPENSSL_BRANCH="openssl-3.2.2"
git clone git@github.com:open-quantum-safe/liboqs.git --single-branch --branch $LIBOQS_BRANCH --depth 1
# set up Python environment, such as with pyenv + venv
pip install --upgrade pip wheel setuptools pytest pytest-xdist psutil jinja2 PyYAML tabulate
./scripts/release-test.sh
```

### oqs-demos

Dockerfiles contain hard-coded OQS version numbers that need updating upon release to avoid them falling out of step with progress.
Furthermore, upon build, Docker images resulting from the build in `oqs-demos` should be tagged to the same version number as `liboqs` as and when they have been built and deployed by the CCI automation. Sample command: `docker tag openquantumsafe/curl:latest openquantumsafe/curl:0.5`. The binary image of chromium has to be built in a bespoke ubuntu image with all prerequisites [as documented](https://github.com/open-quantum-safe/oqs-demos/tree/main/chromium). Be sure to set [-DOQS_DIST_BUILD=ON](https://github.com/open-quantum-safe/liboqs/wiki/Customizing-liboqs#oqs_dist_build) to execute the resultant binary on any CPU. There presently is no docker-based build infrastructure available to generate and test-run this binary.

## Interop test server

Subsequent a successful new release, follow [the documentation at oqs-demos/nginx/fulltest](https://github.com/open-quantum-safe/oqs-demos/tree/main/nginx/fulltest) to install a new interop test server. Possible procedure:
- Update version tags of `liboqs` and `oqs-provider` in `build-ubuntu.sh`
- build server and certificates
- deploy to actual server
All three steps could be performed at once when executed at the configured test server (`test.openquantumsafe.org`).

## Downstream tagging

After a release candidate (RC) passed all internal and downstream project tests, downstream projects --unless following their own release strategy-- should be tagged, too.