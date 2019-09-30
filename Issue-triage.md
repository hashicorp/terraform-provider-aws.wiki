# Triage requirements

For a new issue to be triaged, we need the following information:

## Bugs

* The versions of Terraform and the provider it was found on
* The relevant sections of the Terraform configuration, sufficient to let a maintainer reproduce it
* Error and crash logs

## Feature requests

* The use case for the feature
* [Helpful but not mandatory] Information from AWS documentation about the relevant services or APIs

_Any issues filed that don't include these pieces of information may be closed._

# Triage steps

* Review the issue against the minimum requirements.
* Confirm bugs using the provided information. Add details in comments if needed to clarify.
* If the person who filed the issue needs to answer questions or clarify a detail, add waiting-response to the labels. Our GitHub HashiBot will clear the label if someone else comments.
* Add or change labels as appropriate: bug, enhancement, new-resource, new-data-source
* Remove the needs-triage label
* If urgent, assign to a milestone and alert fellow maintainers

