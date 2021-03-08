DBM supports the following commands. Several Global Flags are supported too. The documentation can also be inspected by running `dbm` from the command line.

* [Prod](#Prod)
* [Dev](#Dev)
* [Check](#Check)
* [Version](#Version)

## Prod
Instructs DBM to target a production version of the image(s) or service(s).

```console
Usage:
  dbm prod <subcommand> [flags] [SERVICES...]

Subcommands:
  build                       Build a Docker image
  config <OUTPUT>             Generate a merged Docker Compose file
  deploy                      Deploy the image(s) as Docker Stack service(s)
  down                        Stop a running container and remove defined containers/networks
  up                          Run a Docker image as container
  stop                        Stop a running container

Options (up only):
  -d, --detached              Run in detached mode
  -t, --terminal              Run in detached mode and start terminal (if supported by image)

Options (build only):
  --no-cache                  Do not use cache when building the image
  --push                      Push image to Docker Registry
  --platforms <PLATFORMS...>  Enabled multi-architecture platforms (comma separated)

Options:
  --tag <TAG>                 Override build tag
```

## Dev
Instructs DBM to target a development version of the image(s) or service(s).

```console
Usage:
  dbm prod <subcommand> [flags] [SERVICES]

Subcommands:
  build                       Build a Docker image
  config <OUTPUT>             Generate a merged Docker Compose file
  deploy                      Deploy the image(s) as Docker Stack service(s)
  down                        Stop a running container and remove defined containers/networks
  up                          Run a Docker image as container
  stop                        Stop a running container

Options (up only):
  -d, --detached              Run in detached mode
  -t, --terminal              Run in detached mode and start terminal (if supported by image)

Options (build only):
  --no-cache                  Do not use cache when building the image
  --push                      Push image to Docker Registry
  --platforms <PLATFORMS...>  Enabled multi-architecture platforms (comma separated)

Options:
  --tag <TAG>                 Override build tag
```

## Check
Checks for potential upgrades of the dependencies defined in `dbm.ini`. Supported repository providers are [GitHub](https://github.com) and [Docker Hub](https://hub.docker.com).

## Version
Displays the current version of DBM.