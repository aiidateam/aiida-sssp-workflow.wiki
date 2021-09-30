Creating a new release consists of the following steps:

1. Preparing release branch
2. Merging
3. PyPI deployment

# Preparing the release branch
## Release types

The [semantic versioning] is used to label the version. i.e. version labels have the form v<major>.<minor>.<patch>-<pre>

- Pre-release: `v0.1.1` to `v0.2.0-rc.1`, the pre-release is useful for demo the new feature before the ironing up and DRY codebase and workflows. Only do pre-release with update the `minor` version label, otherwise it is to much effort to maintain for every small patch release.
- Patch release: v0.1.1 to v0.1.2, only bug fixes
- Minor release: v0.1.1 to v0.2.0, bug fixes and new features that maintain backwards compatibility
- Major release: v0.1.1 to v1.0.0, bug fixes and new features that break backwards compatibility

## Creating the release branch

We use the [gitflow](http://nvie.com/posts/a-successful-git-branching-model/) branching model. In short: since the last release, new features and bug fixes will have been merged into the `develop` branch through pull requests.

### Major or minor release
For major and minor releases, we assume that all the changes in the current develop branch have to be included in the release. As such, branch off the new release branch directly from develop:

```
git fetch origin  # just making sure we are up to date
git checkout origin/develop -b release/3.3.0
```

If `develop` contains changes that cannot be included in the release, you'll need to take a different approach. One option is to follow the approach outlined below for the patch release, i.e. cherry-picking individual commits.

### Patch release
If all of the changes in the current develop branch have to be included in the next release, simply follow the same steps as above.

If not, branch off the new release branch from the latest release tag.

```
git checkout tags/v3.2.1 -b release/3.2.2
```

Since `develop` holds bug fixes that need to go in this patch release, we need to cherry pick the corresponding pull requests and apply them to the release branch. For each PR you want to add to the release, find the corresponding commit hash and add it to the release branch:

```
git cherry-pick <commit-hash>
```

## Pushing the release branch to Github
Once you've prepared the release branch locally, push it to Github. For our major/minor release example:

```
git push origin release/3.3.0
```

## Updating the change log

Go through the pull requests and update the `CHANGELOG.md` file with all significant changes made.

### Major or Minor release
Check pull requests merged into `develop`, since the release branch of the last release was branched off:

1. Find out the time of the last release: `git show v3.2.1`
2. Use date to filter pull requests: `is:pr merged:>2020-10-21 base:develop`

If a pull request introduces or changes functionality, it should be documented. If the documentation is missing, ask the author of the pull request to provide it.

Note: This can take time, but it's a straightforward task, where you can easily ask for help from others.

Patch release
Check pull requests merged into the release branch (filter by `is:pr base:release/v3.2.2`)

Update the version number
Finally, update the source code version in the following files by hand(if they not matched the pre-commit will complain):

```
aiida_sssp_workflow/__init__.py
setup.json
```

Also check the compatibility matrix to see if any changes have to be made.

Commit and push -- your branch is now ready to be released!

# Merging

## Merge release branch into master
Now that the release branch is ready, merge it into master via a pull request. Commit the changes in your local `release/3.3.0` branch with the message `Release `v3.3.0`` Make sure the remote `release/3.3.0` branch is up to date by pushing the local changes, then go to Github and create a pull request to the master branch of the official repository named `Release v3.3.0`.

After the pull request has been approved, merge the PR using the "Merge pull request".

IMPORTANT: Do not use the "Squash and Merge" or "Rebase and Merge" options! The former will squash all the commits into one merge commit, and the latter will create new commit SHAs. For more information on these options, look here.

Once this is complete, pull the changes into your local master branch, tag the final merge commit and push it to the remote:

```
git pull origin master
git tag -a v3.3.0 -m 'Release `v3.3.0`'
git push --tags
```

If you accidentally tagged the wrong commit, you can delete the local and remote tags using the following commands.

```
git tag -d v3.3.0
git push origin --delete v3.3.0
```

With the release tag created, the new release can be built and uploaded to the package repository. However, let's first merge the `master` branch back into `develop`.

## Merge master back into develop
Now we'll merge `master` back into `develop` to add the release and merge commits there.

### Major or Minor release
If there are no commits in develop that are not in master, as is usually the case for major/minor releases, you can simply fast-forward your local develop branch to master:

```
git checkout develop
git merge master
git push origin
```

Patch release
For releases where you have cherry-picked commits, do not merge master directly into `develop`. Instead, create a new temporary branch from `master`, into which you merge develop and then create a pull request from this new branch back into develop.

```
git checkout master
git checkout -b merge_v3.2.2_into_develop
git pull origin develop
git push origin merge_v3.2.2_into_develop
```

After this, create a pull request from the newly created branch into develop. When the pull request is merged delete the merging branch.

# PyPI deployment

The PyPY deployment of this package is take after by the Github action describe in file `.github/workflows/publish-on-pypi.yml`.
Since the fortran code for fermi energy calculation is included in the code base, the build source distribution step which require a manylinux-build image is the main difference from the regular build method.

The action will detect the name of push tag, when it matches with the `v[0-9]+.[0-9]+.[0-9]+*` the action will run and deploy the new version to PyPI. Therefore all version labels mentioned in the [Preparing the release branch]() will trigger this deployment action.