* [Why do my containers start with the prefix 't_' or 'tmp_' instead of the repository name?](https://github.com/markdumay/dbm/wiki/FAQ#why-do-my-containers-start-with-the-prefix-t_-or-tmp_-instead-of-the-repository-name)

## Why do my containers start with the prefix 't_' or 'tmp_' instead of the repository name?
*Dbm* generates a temporary Docker compose file prior to bringing up containers. When using `dbm dev up` or `dbm prod up`, Docker uses the name of the directory where the Docker compose file resides as prefix. On macOS, the name of the temporary directory is typically `/var/folders/.../T` and on Ubuntu `/tmp`. Add the attribute `container_name` to your `docker-compose.yml` file to override this name. This attribute is ignored when deploying Docker Stack services.

```yml
services:
  nginx:
    container_name: "proxy_nginx"
```
