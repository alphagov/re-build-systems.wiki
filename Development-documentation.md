This documentation provides useful information for engineers developing the product. 

## Contributing

Refer to our [Contributing guide](https://github.com/alphagov/re-build-systems/blob/master/CONTRIBUTING.md).

## Build Tools Team configuration

We have a private repository to track the team configuration (terraform variables and keys):
https://github.com/alphagov/re-build-systems-config

## Provisioning an environment w/o Github OAuth

Just leave the `github_client_id` and `github_client_secret` variables in the Terraform configuration empty. Be aware of the risk of having the Jenkins accessible w/o authentication.

## Provisioning Jenkins on your laptop for development

This section is relevant only if you are interested in developing this project.

You need `docker` >= `v18.03.0`.

These commands provision a Docker container running Jenkins on your laptop. These commands should be run from the base folder of this repository.

```
cd docker
docker build -t="jenkins/jenkins-re" .
docker run --name myjenkins -ti -p 8000:80 -p 50000:50000 jenkins/jenkins-re:latest
```

To access the Jenkins browse to [here](http://localhost:8000)

For debugging, you can either:

* access the container as jenkins user:
`docker exec -u 1000 -it myjenkins /bin/bash`

* access the container as root user:
`docker exec -it myjenkins /bin/bash`