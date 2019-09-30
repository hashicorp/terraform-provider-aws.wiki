## How do I learn more about using Terraform and the AWS Provider?

If you're new to all of this, start with the official [tutorial](https://learn.hashicorp.com/terraform/getting-started/install). This will walk you through the basics of using Terraform with AWS. Our [documentation](https://www.terraform.io/docs/providers/aws/index.html) provides a number of usage examples for the available AWS services.

For more specific questions, use the Terraform Providers section of the [Community Portal](https://discuss.hashicorp.com/c/terraform-providers).

You can meet other people who use Terraform at [HashiCorp events](https://www.hashicorp.com/events), including the monthly HUGs and HashiConf.

## When will this pull request be merged?

Due to the high volume of PRs and Issues on the AWS provider, we are not able to review and merge each PR as they come in.

Once a PR no longer has the WIP tag and passes all of the status checks, it is ready for review by the AWS provider team. In order to ensure that PRs are reviewed as quickly as possible, we recommend reviewing the [Checklist for Contribution](https://github.com/terraform-providers/terraform-provider-aws/blob/master/.github/CONTRIBUTING.md#checklists-for-contribution). In particular, we’ll be looking for a complete set of acceptance tests with your own test-run results and a link to a related issue that includes all of the requested elements.

If a PR meets the requirements set out in the Contribution Guide, we prioritize it among the other open issues and pull requests as well as internal requests and requirements. We review and prioritize requests on a weekly basis and release every week. The team is currently working to improve our triage and prioritization process and we look forward to improved timing as we develop a more concrete roadmap for the project. 

_An exception to this rule: any PR that fixes a security issue or a blocking bug on a high usage resource (e.g. EC2 Instances) will be prioritized for immediate review. If a PR fixes a blocking issue, clearly state that at the top of the PR description so that it is prioritized for immediate review._
