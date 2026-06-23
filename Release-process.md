Releases are handled by a [Github Action Workflow](https://github.com/python-social-auth/social-core/blob/master/.github/workflows/release.yml), the status can be seen at the [Actions section](https://github.com/python-social-auth/social-core/actions?query=workflow%3ARelease).

The action is triggered when a new Release is made public, but first the release needs to be properly marked in the [code](https://github.com/python-social-auth/social-core/blob/master/social_core/__init__.py#L1) and [CHANGELOG.md](https://github.com/python-social-auth/social-core/blob/master/CHANGELOG.md) file, this must be done by opening a `Release PR`.

Follow this steps to prepare a new release:

1. Edit `pyproject.toml` and update the release number (some modules still might have this in `__init__.py`).
2. Edit `CHANGELOG.md`, include missing changelog entries and update the `Unreleased` header with the release and proper tag link and date, for social-core it could look like:

   From:
 
     `## [Unreleased](https://github.com/python-social-auth/social-core/)`

   To:
 
     `## [4.0.2](https://github.com/python-social-auth/social-core/releases/tag/4.0.2) - 2021-01-10`

3. Commit your changes following [Conventional Commits](https://www.conventionalcommits.org/), with a commit message similar to:

   `chore: release 4.0.2`

4. Open a pull-request against `master` using the default title matching the commit message:

   `chore: release 4.0.2`

   and fill the needed fields in the PR template

5. Request a review from the team by mentioning `@python-social-auth/maintainers ` in the comments

When merged, somebody in the team needs to issue the release by:

1. Go to [Releases](https://github.com/python-social-auth/social-core/releases)
2. Click the `Draft a new release` button
3. Fill the tag (`4.0.2`) in the `Tag version` input
4. Fill the title (`Release 4.0.2`) in the `Release title` input
5. Copy and paste the changelog section corresponding to the current release as the description
6. Publish it

You can monitor the release action at the link mentioned above.
