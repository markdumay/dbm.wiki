**DBM** supports custom variables in addition to the predefined variables of the [configuration](#https://github.com/markdumay/dbm/wiki/Configuration) file. Any variable starting with the prefix `DBM_` within the `dbm.ini` file is exported to be used by any of the *dbm* commands `build`, `deploy`, `down`, `up`, and `stop`.

For example, the following pseudo code uses the variables `UID` and `GID` to add a non-root user to the Docker image.

1. Use the prefix `DBM_` to define custom variables in **dbm.ini**
```
[...]
DBM_BUILD_UID=1234
DBM_BUILD_GID=1234
DBM_BUILD_USER=myuser
```

2. Expose the custom variables as build arguments in **docker-compose.yml** (removing the `DBM_` prefix)
```
version: "3.7"

services:
  <service-name>:
    image: <image-name>
    build:
      dockerfile: Dockerfile
      context: .
      args:
        BUILD_UID:  "${BUILD_UID}"
        BUILD_GID:  "${BUILD_GID}"
        BUILD_USER: "${BUILD_USER}"
```

3. Define the build arguments with default values in **Dockerfile**
```
ARG BUILD_UID=1001
ARG BUILD_GID=1001
ARG BUILD_USER=user
FROM <base-image>

RUN set -eu; \
    apk update -f; \
    apk --no-cache add -f shadow; \
    rm -rf /var/cache/apk/*; \
    /usr/sbin/groupadd -g "${BUILD_GID}" "${BUILD_USER}"; \
    /usr/sbin/useradd -s /bin/sh -g "${BUILD_GID}" -u "${BUILD_UID}" "${BUILD_USER}"; \
[...]
```