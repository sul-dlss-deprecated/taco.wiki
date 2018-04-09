### Overview
Taco is deployed as a Docker container to AWS' [Elastic Container Service](https://aws.amazon.com/ecs/) (ECS) via CircleCI. The ECS environment consists of an `infrastructure` cluster, a `taco` service, and a container/task definition which is configured via Terraform. CircleCI, when triggered for a deployment, builds and tags a new image, registers the image with [Taco's Docker Hub Repo](https://hub.docker.com/r/suldlss/taco/), registers a new task definition with ECS, then updates the `taco` ECS service.

### Deployment
CircleCI was chosen for its Dockerfile like syntax to create isolated testing and/or deployment environments. This allows for any action to be performed within a configured container without any existing providers. For example, deployments to ECS are performed by installing and configuring the AWS cli and running `aws ecs` commands within the container.

CircleCI also allows for complex workflows for separate testing and deployment actions with optional dependencies. Taco's deployment workflow is currently triggered one of two ways:
* any change to master branch
* pushing a tag matching `/v[0-9]+(\.[0-9]+)*(-demo)/` from any branch