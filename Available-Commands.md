**DBM** supports the following commands. The documentation can also be inspected by running `dbm` from the command line.

* [build](#build)
* [check](#check)
* [config](#config)
* [deploy](#deploy)
* [down](#down)
* [info](#info)
* [stop](#stop)
* [up](#up)
* [version](#version)

## build
Build generates a consolidated Docker Compose file for the targeted environment and builds the specified image(s). The build target is a mandatory argument and can be either 'dev' (development) or 'prod' (production). By default, images are registered locally and support the architecture (CPU and OS) of the host only.

Provide the `--push` and `--platforms` flags to trigger a multi-architecture build instead of a regular build. The resulting image(s) are pushed to a central Docker registry (typically `docker.io`). The build command invokes Docker buildx, which needs to be enabled on the host (and is currently an experimental Docker feature).

The images follow the naming scheme defined in the `docker-compose.yml` files. **DBM** sets the `BUILD_VERSION` and `IMAGE_SUFFIX` environment variables, which can be used to parameterize the individual image names. The `BUILD_VERSION` is retrieved from the `VERSION` file in the source repository. `IMAGE_SUFFIX` is set to `-debug` when targeting a development environment. Use the `--tag` flag to override this
behavior.

```console
Usage:
  dbm build <dev|prod> [flags] [service...]

Examples:
  dbm build dev
  Build development image(s) using docker-compose.yml and docker-compose.dev.yml

  dbm build prod --push --platforms linux/amd64,linux/arm64
  Build production image(s) using docker-compose.yml and docker-compose.dev.yml,
  target two platforms, and push the image(s) to the Docker registry.

Flags:
  --no-cache                  Do not use cache when building the image
  --platforms <platforms...>  Targeted multi-architecture platforms
                              (comma separated)
  --push                      Push image to Docker Registry
  --tag <tag>                 Image tag override

Global Flags:
  -h, --help                  Help for the build command
```

## check
Check validates if any upgrades are available for the dependencies defined in the `dbm.ini` file, if both the source repository and version are specified. Currently supported source repositories are `hub.docker.com` and `github.com`. The version string needs to adhere to semantic versioning standards, with `MAJOR.MINOR` as required fields and `PATCH` optional. The prefix `v` is also optional.

```console
Usage:
  dbm check [flags]

Examples:
  dbm check
  Check for dependency upgrades and display the findings

Global Flags:
  -h, --help                  Help for the check command
```

## config
Config generates a consolidated Docker Compose file for the targeted environment and writes the output to a specified file.

```console
Usage:
  dbm config <dev|prod> <output> [flags]

Examples:
  dbm config dev output.yml
  Generate output.yml using docker-compose.yml and docker-compose.dev.yml

  dbm config prod output.yml
  Generate output.yml using docker-compose.yml and docker-compose.prod.yml

Global Flags:
  -h, --help                  Help for the config command
```

## deploy
Deploy generates a consolidated Docker Compose file for the targeted environment and deploys the defined services as a Docker Stack. The referenced images need to be available either locally or remotely. Build the images prior to the deploy operation if needed.

```console
Usage:
  dbm deploy <dev|prod> [flags] [service...]

Examples:
  dbm deploy dev
  Deploy development images as Docker Stack services

  dbm deploy prod
  Deploy production images as Docker Stack services

Global Flags:
  -h, --help                  Help for the deploy command
```

## down
Down stops the execution of running Docker containers for the targeted environment. Once stopped, the container and related networks are
removed. The referenced image(s) are untouched. It does not stop or remove deployed Docker Stack services.

```console
Usage:
  dbm stop <dev|prod> [flags] [service...]

Examples:
  dbm down dev
  Stops and removes all containers and networks associated with the
  development environment
 
  dbm down prod myservice
  Stops and removes the container and network(s) identified by
  'myservice' associated with the production environment
 
Global Flags:
  -h, --help                  Help for the stop command
```

## info
Info displays the current system information.

```console
Usage:
  dbm info [flags]

Global Flags:
  -h, --help                  Help for the info command
```

## stop
Stop pauses the execution of running Docker containers for the targeted environment. It does not stop or remove deployed Docker Stack services.

```console
Usage:
  dbm stop <dev|prod> [flags] [service...]

Examples:
  dbm stop dev
  Stops all containers associated with the development environment
 
  dbm stop prod myservice
  Stops the production container identified by 'myservice'
 
Global Flags:
  -h, --help                  Help for the stop command
```

## up
Up initiates and starts the containers for the targeted environment. The referenced images need to be available either locally or remotely. Build the images prior to the up operation if needed.

```console
Usage:
  dbm up <dev|prod> [flags] [service...]

Examples:
  dbm up dev
  Starts all development containers and networks
 
  dbm up prod myservice
  Starts the production container and network(s) identified by 'myservice'
 
Flags:
  -d, --detached              Run in detached mode
  -t, --terminal              Start terminal (if supported by image)
      --shell                 Shell to invoke for terminal (defaults to 'sh')

Global Flags:
  -h, --help                  Help for the up command
```

## version
Version displays the current version of **DBM**.

```console
Usage:
  dbm version [flags]

Global Flags:
  -h, --help                  Help for the version command
```