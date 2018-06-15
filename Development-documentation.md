This documentation provides useful information for engineers developing the product. While the main README.md of the repository provides all the steps to provision the infrastructure, that is more geared towards the end-user. Therefore, we need another place for tips, shortcuts, ... that may be useful to the development team. This document is that.

## Build Tools Team configuration

We have a private repository to track the team configuration (terraform variables and keys):
https://github.com/alphagov/re-build-systems-config

## Provisioning an environment w/o Github OAuth

Just leave the `github_organisations` and `github_admin_users` variables in the Terraform configuration empty. Be aware of the risk of having the Jenkins accessible w/o authentication. 