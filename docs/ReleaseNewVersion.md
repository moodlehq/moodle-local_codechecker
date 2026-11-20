# Releasing a new version

This guide is to release a new version of the Code-checker plugin. Remember that when considering the version number to use, that
 this project follows [Semantic Versioning](http://semver.org/), so bump the version number accordingly.

Check the existing PRs and approve those that are applicable to this release.

Create a standard PR to get the version bump reviewed and incorporated upstream. Please **avoid merge commit** for the new
 release merge (use "Rebase and merge" option). Ensure the following have been updated:

* Move the relevant changes from `[Unreleased]` in `CHANGELOG.md` into a release entry headed
  `## [vX.Y.Z] - YYYY-MM-DD`, optionally followed by ` - <<release name>>`.
* Update `version.php`: increase `$plugin->version` and set `$plugin->release` to `X.Y.Z` (without the tag's leading `v`).
* Ensure the release notes are nonempty and no longer than 10,000 characters, the Moodle Marketplace limit.

Create a commit with message, and, optionally, anything worth commenting in the commit description:

```
Bump to YYYYMMDDXX (vX.Y.Z) - <<release name, if any>>
```

Release initiation must be performed by a human. Agents may prepare and validate release changes, but must not create or push
release tags or trigger publishing workflows.

Once the version bump PR has been reviewed, incorporated upstream, and passed CI, a human tags the tested commit:

```
$ git tag -a vX.Y.Z -m "Code checker vX.Y.Z - <<release name, if any>>"
$ git push origin vX.Y.Z
```

Pushing the tag runs `.github/workflows/moodle-release.yml`, which:

1. Checks out the tag and extracts its release entry from `CHANGELOG.md`.
2. Validates the release notes and creates the GitHub release.
3. Packages the tagged plugin, including its bundled dependencies, and submits it with the extracted notes to Moodle Marketplace.

The Marketplace submission requires the repository's `MOODLE_MARKETPLACE_TOKEN` Actions secret.
Check both jobs in the workflow run before considering the release complete.

## Retrying a failed submission

A human can use the workflow's **Run workflow** control on `main`, supplying the existing release tag in the `tag` input.
The workflow checks out that tag, updates its GitHub release, and retries the Marketplace submission.
The tag must contain `CHANGELOG.md` with a matching release entry.

Before retrying, verify that Marketplace has not already accepted the version: submitting the same plugin version again may fail.
Do not move an existing release tag to change the published package; prepare a new version instead.
