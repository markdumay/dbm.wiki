* [How do I integrate DBM into my GitHub workflows?](#how-do-i-integrate-dbm-into-my-github-workflows)
* [Why did you create this repository?](#why-did-you-create-this-repository)
* [Why do my containers start with the prefix 't_' or 'tmp_' instead of the repository name?](#why-do-my-containers-start-with-the-prefix-t_-or-tmp_-instead-of-the-repository-name)
* [Why would I want to track dependencies?](#why-would-i-want-to-track-dependencies)
* [What is this `dbm.digest` file?](#what-is-this-dbm.digest-file)

## How do I integrate DBM into my GitHub workflows?
Using DBM from within a GitHub workflow is no different than using it from the command line. The repository [restic-unattended](https://github.com/markdumay/restic-unattended) contains examples for testing the [building of development and production images](https://github.com/markdumay/restic-unattended/blob/main/.github/workflows/docker.yml), [checking for dependency upgrades](https://github.com/markdumay/restic-unattended/blob/main/.github/workflows/check.yml), and automated [pushing of images to Docker Hub](https://github.com/markdumay/restic-unattended/blob/main/.github/workflows/push.yml). If DBM is added as submodule to your repository, be sure to checkout the repository files recursively though.

```yml
jobs:
  <job>:
    runs-on: ubuntu-20.04
    steps:
      - name: Checkout
        uses: actions/checkout@v2
        with:
          submodules: recursive
```

## Why did you create this repository?
I have been using Docker Compose extensively during the development and testing of my own Docker images. Moving from development images to production images lead me to define separate Docker Compose configuration files for each environment. Using multiple `-f` flags for each iteration and test run soon became a tedious job. **DBM** was built to simplify the commands needed for each development iteration. Its features were soon expanded when using the utility from within GitHub workflows, to further automate the deployment of images and checking of dependencies.

## Why do my containers start with the prefix 't_' or 'tmp_' instead of the repository name?
**DBM** generates a temporary Docker compose file prior to bringing up the containers. When using `dbm dev up` or `dbm prod up`, Docker uses the name of the directory where the Docker compose file resides as prefix. On macOS, the name of the temporary directory is typically `/var/folders/.../T` and on Ubuntu `/tmp`. Add the attribute `container_name` to your `docker-compose.yml` file to override this name. This attribute is ignored when deploying Docker Stack services.

```yml
services:
  nginx:
    container_name: "proxy_nginx"
```

## Why would I want to track dependencies?
Many code examples simply omit any tags and implicitly use the `latest` tag by default. Although this works for prototyping, it is not a recommended practice when using images in production. Especially when debugging an issue it is important to be able to inspect the exact configuration and the precise source files used. By defining the dependencies and their version, you can pinpoint the (base) image and source code repositories used for a specific Docker image. Embedding the command `dbm check` into your CI/CD workflow allows you to automatically detect if any newer versions are available. 

> Please be aware that existing tags can be modified by the repository owner (the `latest` tag is a good example) at any time. To really pin the (base) images, use the SHA digest instead of a version tag. The [Docker Documentation](https://docs.docker.com/engine/reference/commandline/pull/#pull-an-image-by-digest-immutable-identifier) contains more information.

## What is this `dbm.digest` file?
The `dbm.digest` file tracks the so-called digests of remote Docker images and GitHub repositories. This digest is a cryptographic hash that allows you to verify both the integrity and authenticity of an object. By design, Docker image tags (such as `latest`) are mutable, so there is no guarantee you are using the image you intended to use. Not only complicates this debugging, it also introduces the risk of a man-in-the-middle attack.