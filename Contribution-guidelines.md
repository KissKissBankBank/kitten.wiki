- [Contributing](#contributing)
- [Labels on Pull Request](#labels-on-pull-request)
- [Merging](#merging)

## Contributing

- [Create a pull request](https://github.com/KissKissBankBank/kitten/compare) on GitHub with a clear title in English.
- [Tag it](#labels-on-pull-request) with the right labels: `Needs reviews`, `Needs testing` or `Work in progress`.
- Update the `CHANGELOG.md` under the [unreleased] section with the following syntax:
```md
- Breaking change: a breaking change.
- Feature: a new feature.
- Fix: a fix.
```
- Update the `KARL_CHANGELOG.md` under the [unreleased] section if you added some updates to the styleguide.

## Labels on Pull Request

As the pull request owner, please tags your pull request following these rules:

- `Breaking change`: the PR needs a specific release planned with the repository admin collaborators.
- `Needs product review`: the PR needs a review from the KissKissBankBank product team.
- `Needs review`: the PR needs a technical review.
- `Standby`: the PR is not being developed anymore. The reason should be mentioned in the description or in a comment.
- `Work in progress` : the owner of the PR is working on the branch.

You can mix the tags together, for example:

- `Breaking change` + `Needs review` : the PR needs a specific release planned with the repository admin collaborators and can be reviewed.
- `Breaking change` + `Needs review` + `Standby` : the PR can be reviewed. It won't be merged until a specific release is planned by the repository admin collaborators.
- `Standby` + `Needs review`: the PR cannot be merged but still needs a technical review.

## Merging

Merging is done by the branch owner (or by an admin if you don't have the rights).

- Make sure the code has been reviewed by someone.
- Make sure it has been tested.
- Merge using `Squash and merge` on GitHub.
- Delete the branch.