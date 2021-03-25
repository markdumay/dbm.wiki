**DBM** supports versioning of dependencies. Dependencies are identified by the pattern `DBM_*_VERSION` as a variant to a custom variable. Invoking the command `check` scans all dependencies and verifies if a newer version is available in a repository. Currently supported repository providers are `github.com` and `hub.docker.com`. The algorithm expects a semantic versioning pattern, following the pattern `MAJOR.MINOR.PATCH` with a potential extension. The matching is not strict, as version strings consisting of only `MAJOR` or `MAJOR.MINOR` are also considered valid. A `v` or `V` prefix is optional. Dependencies are exported as environment variables in similar fashion to custom variables. The provider url is removed in this case. Next to versioning, **DBM** also tracks the digests of supported providers. This allows pinning of Docker images to a specific version.

## Input Definitions
The format of a dependency takes the following form:
```
DBM_<IDENTIFIER>_VERSION=<MAJOR>[.MINOR][.PATCH][EXTENSION]
DBM_<IDENTIFIER>_VERSION=[{http|https}]<PROVIDER>[/r]/<OWNER>/<REPO> [{v|V}]<MAJOR>[.MINOR][.PATCH][EXTENSION]
```

The following dependency definitions are all valid examples.
```ini
DBM_GOLANG_VERSION=https://hub.docker.com/_/golang 1.16-buster
DBM_ALPINE_GIT_VERSION=https://hub.docker.com/r/alpine/git v2.30
DBM_RESTIC_VERSION=github.com/restic/restic 0.12.0 # this is a comment
DBM_ALPINE_VERSION=3.12
```

The following *version strings* are examples of valid or invalid inputs:
| Version string           | Format  | Comments |
|--------------------------|---------|----------|
| `1.14-buster`            | Valid   | `MAJOR='1'`, `MINOR='14'`, `EXTENSION='-buster'` |
| `1.14.15`                | Valid   | `MAJOR='1'`, `MINOR='14'`, `PATCH='15'` |
| `alpine3.13`             | Invalid | Starts with `EXTENSION='alpine'` instead of `MAJOR` |
| `windowsservercore-1809` | Invalid | Starts with `EXTENSION='windowsservercore'` instead of `MAJOR` |


## Identifying upgrades
Invoking the command `check` scans all dependencies for potential version updates. See the [check](https://github.com/markdumay/dbm/wiki/Available-Commands#check) command documentation for more details.

## Using tags in build files
**DBM** exports all valid dependencies as environment variables, without the prefix `DBM_`. For example, the dependency `DBM_ALPINE_VERSION` is exported as the environment variable `ALPINE_VERSION`. The value captures the literal value defined in `dbm.ini`, for example `3.12.2`. The following three modifications are needed to use this version tag in an image build.

**1. Define the dependency in `dbm.ini`**

```ini
DBM_ALPINE_VERSION=hub.docker.com/_/alpine 3.13.2
```

**2. Include the version tag as build argument in `docker-compose.dev.yml` and `docker-compose.prod.yml`**

The argument `ALPINE_VERSION: "${ALPINE_VERSION}"` exposes `ALPINE_VERSION` as build argument. Update the `<service-name>` and `<test|prod>` build target in below Docker Compose configuration as needed.
```yml
services:
  <service-name>:
    build:
      dockerfile: Dockerfile
      context: .
      args:
        BUILD_TARGET: <test|prod>
        ALPINE_VERSION: "${ALPINE_VERSION}"
```

**3. Include the version tag as build argument in `Dockerfile`**

The variable `"${ALPINE_VERSION?version}"` instructs Docker to treat `ALPINE_VERSION` as a mandatory value and to terminate the build in case it is missing. It will then return an error message showing `version` is undefined.
```Dockerfile
ARG ALPINE_VERSION
FROM alpine:"${ALPINE_VERSION?version}"
```

## Using digests in build files
Similarly to the version information, DBM also exports the digest of a dependency. For example, the digest of the dependency `DBM_ALPINE_VERSION` is exported as the environment variable `ALPINE_DIGEST`. Its value is retrieved from the local digest file `dbm.digest` and looks similar to `sha256:a75afd8b57e7f34e4dad8d65e2c7ba2e1975c795ce1ee22fa34f8cf46f96a3be`. Be sure to run `dbm check` to retrieve the initial values, following the principle of *trust on first use*. Modify the base `docker-compose.yml` file as follows.

```yml
version: "3.7"

services:
  alpine-test:
    image: "alpine@${ALPINE_DIGEST}"
```
