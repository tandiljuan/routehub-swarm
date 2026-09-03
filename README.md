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

## Database

The CI/CD system is responsible for the database deployment and migrations.

The first step is to create a repository in **soft serve**, our self-hosted git server.

```bash
ssh soft repo create rh-db
```

Add `soft` as a remote repository in your local [routehub-dbschem](https://github.com/tandiljuan/routehub-dbschem) repo.

```bash
git remote add soft soft:rh-db.git
```

Configure the repository to trigger the Laminar webhook on every push.

```bash
ssh soft repo webhook create rh-db "http://webhook.cicd.si.internal/laminar" -c json -e push
```

To deploy the service, you must set the following three secrets per environment. The example below uses the _test_ environment (indicated by `tst` in the secret names); adjust the environment as needed and replace the `your_db_...` placeholders with actual values.

```bash
echo 'your_db_name' | docker secret create rh_tst_db_name -
echo 'your_db_user' | docker secret create rh_tst_db_user -
echo 'your_db_pass' | docker secret create rh_tst_db_pass -
```

To deploy to the _test_ environment, create the `env/tst` branch in your code repository, following the project convention. Pushing this branch to the self-hosted repository, as shown below, triggers the deployment process.

```bash
git push -f -u soft env/tst
```

You can monitor the deployment progress in Laminar's dashboard (refer to the **sis** documentation for details on accessing the dashboard). Once it completes successfully, use the following command to connect to the database.

```bash
docker run -it --rm \
--name tmp_db_test \
--network rh_tst_db \
--entrypoint psql \
postgres:18-alpine postgresql://your_db_user:your_db_pass@db.tst.rh.internal/your_db_name
```

Once connected, list the available tables.

```psql
your_db_name=# \dt
```

## REST API

The CI/CD system is responsible for pulling the code from the latest push, building the container image and deploying it to the Swarm cluster.

Create a repository in **soft serve**.

```bash
ssh soft repo create rh-api
```

Add the self-hosted git server as the remote repository in your local [routehub-fastapi](https://github.com/tandiljuan/routehub-fastapi) repo.

```bash
git remote add soft soft:rh-api.git
```

Configure the repository to send webhooks on push.

```bash
ssh soft repo webhook create rh-api "http://webhook.cicd.si.internal/laminar" -c json -e push
```

Next, set the secrets required by the service. Make sure to set them for the right environment (here, `tst` for the test environment) and update the placeholders with your own values.

```bash
echo 'your_api_auth' | docker secret create rh_tst_api_auth -
echo 'your_engine_host' | docker secret create rh_tst_engine_host -
echo 'your_engine_port' | docker secret create rh_tst_engine_port -
echo 'your_engine_auth' | docker secret create rh_tst_engine_auth -
```

Continuing the test environment example, create the `env/tst` branch in your local code repository. After committing the changes you want to deploy, push the branch to soft serve to trigger the deployment process.

```bash
git push -f -u soft env/tst
```

Check the deployment status in Laminar's dashboard. Once it completes successfully, use the following command to send a request to the REST API. The `RH_API_IP` and `RH_API_PORT` values depend on the reverse proxy configuration; see the **sis** documentation for how these are assigned.

```bash
RH_API_IP='127.0.0.1'; \
RH_API_HOST='api.tst.rh.com'; \
RH_API_PORT='51080'; \
RH_API_AUTH='your_api_auth'; \
curl -w "\n" --verbose \
  --resolve "${RH_API_HOST}:${RH_API_PORT}:${RH_API_IP}" \
  --header "Authorization: ${RH_API_AUTH}" \
  --header 'Accept: application/json' \
  "http://${RH_API_HOST}:${RH_API_PORT}/vehicles"
```
