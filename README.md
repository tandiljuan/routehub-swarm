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

## CI/CD Set Up

This section covers copying the scripts and configuration files the CI/CD system needs to build the applications and run the services.

Get the container ID of the Laminar instance where the files will be copied.

```bash
LAMINAR_CONTAINER_ID=$(docker ps | grep si_cicd_laminar | cut -d' ' -f1)
```

The following command copies the application's CI/CD job scripts into the container running Laminar.

```bash
docker cp ./cicd/jobs/. $LAMINAR_CONTAINER_ID:/var/lib/laminar/cfg/jobs/
```

The following command copies the application's Swarm configuration files to the same container.

```bash
docker cp ./stack $LAMINAR_CONTAINER_ID:/var/lib/laminar/cfg/
```

## Swarm Labels

Apply the following label(s) to the nodes where you want each environment to run. You can use one or more nodes per environment and set one or more environments on each node.

Replace the `REPLACE_WITH_NODE_NAME` placeholder with the name of the node where you want to set the label, and `REPLACE_WITH_ENVIRONMENT` with the environment name(s) you'll use (for example, `prd`).

```bash
docker node update --label-add rh.env.REPLACE_WITH_ENVIRONMENT=true REPLACE_WITH_NODE_NAME
```

The following command sets the label on the nodes that will run the REST API. You can use multiple nodes, as long as each also has the environment label set; eligible nodes are selected by matching both labels (environment and service).

```bash
docker node update --label-add rh.service.api=true REPLACE_WITH_NODE_NAME
```

The following command defines where the database will run. The database runs as a single replica, so configure this label on exactly one node to pin the service there. Otherwise, Swarm may schedule the database on a different eligible node, resulting in unexpected behavior or data availability issues.

```bash
docker node update --label-add rh.service.db.REPLACE_WITH_ENVIRONMENT=true REPLACE_WITH_NODE_NAME
```
