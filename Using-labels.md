The AWS provider has a label for each of the resources, support services, that have been implemented (e.g `service/ec2`, `service/s3`). In addition to the service labels we have `new-resource` for newly added Terraform resources, `upstream` for AWS upstream issues, `upstream-terraform` for upstream Terraform related issues, and finally `question` for calling out community member questions.

A GitHub Action automatically applies `needs-triage` to new issues. This will be removed by a maintainer when the issue has been assessed.

Many labels are automatically applied by HashiBot, but a maintainer may need to update or add things, especially the service labels on bug reports, and `new-resource` or `new-data-source`.