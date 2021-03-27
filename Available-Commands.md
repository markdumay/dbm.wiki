**DBM** supports the following commands. The documentation can also be inspected by running `dbm` from the command line.

* [build](#build)
* [check](#check)
* [deploy](#deploy)
* [down](#down)
* [generate](#generate)
* [info](#info)
* [remove](#remove)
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
      --config <file>         Config file to use (defaults to dbm.ini)
  -h, --help                  Help for the build command
```

## check
Check validates if any upgrades are available for the dependencies defined in the `dbm.ini` file, if both the source repository and version are specified. Currently supported source repositories are `hub.docker.com` and `github.com`. The version string needs to adhere to semantic versioning standards, with `MAJOR.MINOR` as required fields and `PATCH` optional. The prefix `v` is also optional.

Next to the version information, the check commands also validates the digests of the defined dependencies. The digest retrieved from the repository or image source is compared to the locally stored digest (typically in the `dbm.digest` file). A warning is displayed if the two digests differ. If no local digest is available, the retrieved digest is appended to the local digest file. Obsolete local digests are removed.

```console
Usage:
  dbm check [flags]

Examples:
  dbm check
  Check for dependency upgrades and display the findings

Flags:
  --no-digest                 Skip validation of digests

Global Flags:
      --config <file>         Config file to use (defaults to dbm.ini)
  -h, --help                  Help for the check command
```

Invoking the command `check` scans all dependencies for potential version updates. The outcome for each dependency can be one of the following:

* **No repository link, skipping** - The dependency does not specify a repository, e.g. `DBM_ALPINE_VERSION=3.12`.
* **Malformed, skipping** - At least one of the mandatory arguments `PROVIDER`, `OWNER`, `REPO`, or `MAJOR` is missing. For example, in the dependency `DBM_RESTIC_VERSION=github.com/restic 0.12.0` the `REPO` is missing.
* **Provider not supported, skipping** - The specified provider is not supported, currently only `github.com` and `hub.docker.com` are supported. For example. `DBM_YAML_VERSION=gopkg.in/yaml.v2 v2.4.0` refers to the unsupported provider `gopkg.in`.
* **No tags found, skipping** - The repository did not return any tags matching the (optional) extension. Ensure the `OWNER` and `REPO` are correct.
* **Different digest found** - The local digest does not match the remote digest.
* **Different version found** - The repository returned a different version as latest (which might be newer). It is recommended to verify the available release and to update the dependency version as required.

## deploy
Deploy generates a consolidated Docker Compose file for the targeted environment and deploys the defined services as a Docker Stack. By convention, all services and networks defined in the specified Docker Compose file are deployed. The referenced images need to be available either locally or remotely. Build the images prior to the deploy operation if needed.

```console
Usage:
  dbm deploy <dev|prod> [flags]

Examples:
  dbm deploy dev
  Deploy development images as Docker Stack services

  dbm deploy prod
  Deploy production images as Docker Stack services

Flags:
  --tag <tag>                 Image tag override

Global Flags:
      --config <file>         Config file to use (defaults to dbm.ini)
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
      --config <file>         Config file to use (defaults to dbm.ini)
  -h, --help                  Help for the stop command
```

## generate
Generate creates a consolidated Docker Compose file for the targeted environment and writes the output to a specified file.

```console
Usage:
  dbm generate <dev|prod> <output> [flags]

Examples:
  dbm generate dev output.yml
  Generate output.yml using docker-compose.yml and docker-compose.dev.yml

  dbm generate prod output.yml
  Generate output.yml using docker-compose.yml and docker-compose.prod.yml

Flags:
  --tag <tag>                 Image tag override

Global Flags:
      --config <file>         Config file to use (defaults to dbm.ini)
  -h, --help                  Help for the generate command
```

## info
Info displays the current system information.

```console
Usage:
  dbm info [flags]

Global Flags:
      --config <file>         Config file to use (defaults to dbm.ini)
  -h, --help                  Help for the info command
```

## remove
Remove deletes a previously deployed Docker Stack for the targeted environment. By convention, all services and networks contained within the stack are removed (unless referenced externally). The remove commands waits for all deployed services and networks to be fully removed from the system.

```console
Usage:
  dbm remove <dev|prod> [flags]

Examples:
  dbm remove dev
  Remove all development services and networks within the Docker Stack

  dbm remove prod
  Remove all production services and networks within the Docker Stack

Global Flags:
      --config <file>         Config file to use (defaults to dbm.ini)
  -h, --help                  Help for the remove command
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
      --config <file>         Config file to use (defaults to dbm.ini)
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
      --tag <tag>             Image tag override

Global Flags:
      --config <file>         Config file to use (defaults to dbm.ini)
  -h, --help                  Help for the up command
```

## version
Version displays the current version of **DBM**.

```console
Usage:
  dbm version [flags]

Global Flags:
      --config <file>         Config file to use (defaults to dbm.ini)
  -h, --help                  Help for the version command
```