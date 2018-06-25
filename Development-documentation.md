This documentation provides useful information for engineers developing the product. 

## Contributing

Refer to our [Contributing guide](https://github.com/alphagov/re-build-systems/blob/master/CONTRIBUTING.md).

## Build Tools Team configuration

We have a private repository to track the team configuration (terraform variables and keys):
https://github.com/alphagov/re-build-systems-config

## Provisioning an environment w/o Github OAuth

Just leave the `github_client_id` and `github_client_secret` variables in the Terraform configuration empty. Be aware of the risk of having the Jenkins accessible w/o authentication. 