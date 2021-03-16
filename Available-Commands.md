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

Provide the '--push' and '--platforms' flags to trigger a multi-architecture build instead of a regular build. The resulting image(s) are pushed to a central Docker registry (typically docker.io). The build command invokes Docker buildx, which needs to be enabled on the host (and is currently an experimental Docker feature).

The images follow the naming scheme defined in the docker-compose.yml files. DBM sets the BUILD_VERSION and IMAGE_SUFFIX environment variables, which can be used to parameterize the individual image names. The BUILD_VERSION is retrieved from the VERSION file in the source repository. IMAGE_SUFFIX is set to '-debug' when targeting a development environment. Use the '--tag' flag to override this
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