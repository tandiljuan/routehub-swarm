# RouteHub Docker Swarm

This document covers the steps needed to run the [RouteHub](https://github.com/tandiljuan/routehub-fastapi) platform on a Docker Swarm cluster.

This project builds on top of the [sis](https://github.com/tandiljuan/sis) project. Make sure to follow all of its instructions to get a Swarm cluster up and running before continuing with this document.

## Conventions

All services related to the application run under a defined environment. There can be as many environments as needed and each is tied to a branch name in the code repositories. The table below shows an example mapping between branch and environment. You can use these examples or define your own environments, but make sure to follow the `env/name` convention for branch names (with the exception of production).

| Git Branch         | Environment | Name                    |
| :----------------- | :---------- | :---------------------- |
| `master` or `main` | `prd`       | Production              |
| `env/stg`          | `stg`       | Stage                   |
| `env/tst`          | `tst`       | Test                    |
| `env/dev`          | `dev`       | Development             |
| `env/foobar`       | `foobar`    | Your Custom Environment |

## Helper Containers

During the CI/CD pipeline, some jobs require additional tools to complete their tasks. Since the CI/CD system has access to Docker, we can make these tools available as containers.

This section covers building the container images with the tools used during the CI/CD process.

### Generic Tools

This image includes generic tools such as `git`.

```bash
DOCKER_BUILDKIT=1 \
docker build \
    --force-rm \
    --memory 500m \
    --file ./cicd/Containerfile.tools \
    --tag localhost:5000/routehub/cicd-tools \
    ./cicd/
```

Push the image to the local registry.

```bash
docker push localhost:5000/routehub/cicd-tools
```

Remove the temporary local image.

```bash
docker rmi localhost:5000/routehub/cicd-tools
```

### Atlas

This section builds the container image containing the [Atlas](https://github.com/ariga/atlas) database migration tool.

```bash
DOCKER_BUILDKIT=1 \
docker build \
    --force-rm \
    --memory 500m \
    --file ./cicd/Containerfile.atlas \
    --tag localhost:5000/routehub/atlas \
    --target rh-atlas \
    ./cicd/
```

Push the image to the local registry.

```bash
docker push localhost:5000/routehub/atlas
```

Remove the temporary local image.

```bash
docker rmi localhost:5000/routehub/atlas
```
