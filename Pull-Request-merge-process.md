- [Pull Requests](https://github.com/terraform-providers/terraform-provider-aws/wiki/Pull-Request-review)
    - [Pull Request Review Process](https://github.com/terraform-providers/terraform-provider-aws/wiki/Pull-Request-review#pull-request-review-process)
        - [Dependency Updates](https://github.com/terraform-providers/terraform-provider-aws/wiki/Pull-Request-review#dependency-updates)
            - [AWS Go SDK Updates](https://github.com/terraform-providers/terraform-provider-aws/wiki/Pull-Request-review#aws-go-sdk-updates)
            - [Terraform Updates](https://github.com/terraform-providers/terraform-provider-aws/wiki/Pull-Request-review#terraform-updates)
    - [Pull Request Merge Process](#pull-request-merge-process)
    - [Pull Request Types to CHANGELOG](#pull-request-types-to-changelog)

# Pull Request Merge Process

- Add this pull request to the upcoming release milestone
- Add any linked issues that will be closed by the pull request to the same upcoming release milestone
- Edit the PR title as needed to clearly identify the nature of the change
- Merge the pull request using 'squash and merge' as the default
- Delete the branch (if the branch is on this repository)
- Determine if the pull request should have a CHANGELOG entry by reviewing the [Pull Request Types to CHANGELOG section](#pull-request-types-to-changelog). If so, update the repository `CHANGELOG.md` by directly committing to the `master` branch (e.g. editing the file in the GitHub web interface). See also the [Extending Terraform documentation](https://www.terraform.io/docs/extend/best-practices/versioning.html) for more information about the expected CHANGELOG format.
- GitHub HashiBot will leave a comment and close any related issues on the same milestone, when the release has been completed.

# Pull Request Types to CHANGELOG

The CHANGELOG is intended to show operator-impacting changes to the codebase for a particular version. If every change or commit to the code resulted in an entry, the CHANGELOG would become less useful for operators. The lists below are general guidelines on when a decision needs to be made to decide whether a change should have an entry.

## Changes that should have a CHANGELOG entry:

- New Resources and Data Sources
- New full-length documentation guides (e.g. EKS Getting Started Guide, IAM Policy Documents with Terraform)
- Resource and provider bug fixes
- Resource and provider enhancements
- Deprecations
- Removals

## Changes that may have a CHANGELOG entry:

- Dependency updates: If the update contains relevant bug fixes or enhancements that affect operators, those should be called out.

## Changes that should _not_ have a CHANGELOG entry:

- Resource and provider documentation updates
- Testing updates