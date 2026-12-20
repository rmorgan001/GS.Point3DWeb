# Changelog

What changed in each release of GS Point3D Web. Downloads are on the [Releases page](https://github.com/rmorgan001/GS.Point3DWeb/releases).

**Making a release:** in one pull request, move what's under **Unreleased** into a new `## [x.y.nn] - yyyy-mm-dd` section and set the version (`<Version>` in `Directory.Build.props`). The patch is two digits and goes up by one each release (1.1.06, then 1.1.07; the last release before this rule is 1.1.5). Merge it, then push the tag `vx.y.nn` on that merge. The release workflow puts that section at the top of the release's notes, and stops if the tag and the version in the files disagree.

Keep **Unreleased** up to date as you go: one entry per change, each saying what it means for the user.

## [Unreleased]
