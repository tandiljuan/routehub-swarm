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
