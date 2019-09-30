# Weekly release

- Create a [milestone](https://github.com/terraform-providers/terraform-provider-aws/milestones) for the next release that follows the one in progress (generally, the next milestone will be a minor version increase, unless previously decided on a major or patch version)
- Check the existing release milestone for open items and either work through them or move them to the next milestone
- Run the HashiCorp (non-OSS) TeamCity release job with the `DEPLOYMENT_TARGET_VERSION` matching the expected release milestone and `DEPLOYMENT_NEXT_VERSION` matching the next release milestone
- Wait for the TeamCity release job and TeamCity website deployment jobs to complete either by watching the build logs or Slack notifications
- Close the release milestone
- Create a new GitHub release with the release title exactly matching the tag and milestone (e.g. `v2.22.0`). This will trigger [HashiBot](https://github.com/apps/hashibot) release comments.

# Bugfix releases

After a release, we may start getting reports of bugs that were introduced. In the case of a suspected regression like this, the first things to look at are:

- How “on fire” is it?
- If there are multiple GH issues opened, how many are there?
- How many upvotes on them? As an example, 5-10 upvotes in the first 1-2 hours of an issue being opened is pretty “hot”.

Whether to do a bugfix release or wait until the next regularly scheduled one depends on scope and severity. For something that is less core or less commonly used, waiting might make sense. For something that impacts a lot of users or is core functionality (large parts of EC2, VPC, autoscaling resources, for example), a quick bugfix release might be more appropriate. 

Comment on the bug reports:

- Acknowledge the problem and the impact of it.
- If you are able to quickly find where the bug/regression was introduced, link to that PR.
- Note which version of the provider the regression is introduced in. You can provide instructions for how to pin to a specific earlier version if that would be helpful. Also highlight all affected versions of TF and the provider - this helps avoid noisy comments like “I’m also seeing this in version X.Y.Z” if we already know that version is affected.
- Note the next steps if known (working on a bugfix release, fix in the next scheduled release, troubleshooting further). If you need to ask for more information to continue troubleshooting and identifying the problem, do that as well.
- If you are able to identify a workaround, leave examples of how to use the workaround.
- Tag the issue as appropriate (bug, regression, the service(s) affected, etc)
- Assign it to someone - this helps make sure it doesn’t get missed or forgotten
- Assign a milestone to it (either scheduled or a new bugfix one) - this also helps make sure it gets fixed quickly

In order to focus conversation about the issue in one place, you may need to do a few things:

- Comment on the PR that introduced the regression with a link to the new issue, and lock the original PR
- You may need to do the same for the issue fixed by that PR if people are commenting there as well
- If you are planning to do a bugfix release that reverts a change (as opposed to a new fix), that will re-introduce the behavior noted in the original issue, so comment and link to the new issue and give context for the revert
- If multiple issues were created for the regression, consolidate to one of them, comment with links on the others and lock them
- It can help to re-title the issue to include various ways that people might search for it (such as including names of affected services or errors or similar)
- Let support know in #support-terraform in slack - you can provide a link to the new issue for tracking the regression and let them know next steps, workarounds, expected timeline, etc, to help them manage any incoming support workload that may come from this