* Why did you create this repository?
* [Why do my containers start with the prefix 't_' or 'tmp_' instead of the repository name?](https://github.com/markdumay/dbm/wiki/FAQ#why-do-my-containers-start-with-the-prefix-t_-or-tmp_-instead-of-the-repository-name)

## Why did you create this repository?
I have been using Docker Compose intensively during the development and testing of my own Docker images. Moving from development images to production images lead me to define separate Docker Compose configuration files for each environment. Using multiple `-f` flags for each iteration and test run soon became a tedious job. **DBM** was built to simplify the commands needed for each development and test iteration. Its features were soon expanded when using the utility from within GitHub workflows, to further automate the deployment of images and checking of dependencies.

## Why do my containers start with the prefix 't_' or 'tmp_' instead of the repository name?
**DBM** generates a temporary Docker compose file prior to bringing up containers. When using `dbm dev up` or `dbm prod up`, Docker uses the name of the directory where the Docker compose file resides as prefix. On macOS, the name of the temporary directory is typically `/var/folders/.../T` and on Ubuntu `/tmp`. Add the attribute `container_name` to your `docker-compose.yml` file to override this name. This attribute is ignored when deploying Docker Stack services.

```yml
services:
  nginx:
    container_name: "proxy_nginx"
```
