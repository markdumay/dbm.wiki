**DBM** supports several advanced settings through a `dbm.ini` file. An example `sample.ini` is available in the git [repository](https://github.com/markdumay/dbm).

| Variable              | Required | Example                   | Description |
|-----------------------|----------|---------------------------|-------------|
| `DOCKER_WORKING_DIR`  | `No`     | `./`                      | Working directory for building Docker images |
| `DOCKER_BASE_YML`     | `No`     | `docker-compose.yml`      | Base configuration of the Docker image using Docker Compose notation |
| `DOCKER_PROD_YML`     | `No`     | `docker-compose.prod.yml` | Production modifications to the base configuration |
| `DOCKER_DEV_YML`      | `No`     | `docker-compose.dev.yml`  | Development modifications to the base configuration |
| `DOCKER_SERVICE_NAME` | `No`     | `example`                 | Prefix to use when deploying images as services |
