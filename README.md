*This project has been created as part of the 42 curriculum by rammisse.*

# Inception

**Docker Compose · NGINX · WordPress · PHP-FPM · MariaDB**

A WordPress installation split across three containers. NGINX accepts HTTPS requests, PHP-FPM executes WordPress, and MariaDB stores the site data. Only port 443 is published on the host.

[User guide](USER_DOC.md) · [Developer guide](DEV_DOC.md) · [Compose configuration](srcs/docker-compose.yml)

## Description

A request reaches NGINX over TLS. NGINX serves static files from the shared site directory and forwards PHP requests to `wordpress:9000`. WordPress connects to MariaDB over the Compose bridge network.

| Service | Role | What to inspect |
| --- | --- | --- |
| NGINX | HTTPS, static files and FastCGI routing | [Server configuration](srcs/requirements/nginx/conf/nginx.conf) |
| WordPress | PHP-FPM and site initialization | [Startup script](srcs/requirements/wordpress/tools/wordpress.sh) |
| MariaDB | Database initialization and persistence | [Startup script](srcs/requirements/mariadb/tools/mariadb.sh) |

## Instructions

Use a Linux development VM with Docker, Docker Compose and Make. The [Makefile](Makefile) invokes `docker-compose`. If your installation provides `docker compose`, use the override below.

1. Map `rammisse.42.fr` to the VM address in the local hosts file. For a browser on the same VM, use `127.0.0.1 rammisse.42.fr`.
2. Check the storage paths in the Makefile and Compose file. Both expect `/home/rammisse/data`. If you change the base path, update both files.
3. Configure `srcs/.env` locally. Use fresh values for every password and keep your local changes out of commits. The services read the following settings.

| Group | Variables |
| --- | --- |
| Domain | `DOMAIN_NAME` |
| Database | `MYSQL_DB`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD` |
| Administrator | `WP_ADMIN_USER`, `WP_ADMIN_PWD`, `WP_ADMIN_MAIL` |
| Author | `WP_USER`, `WP_USER_PWD`, `WP_USER_MAIL` |

### Start and inspect

```sh
make COMPOSE="docker compose -f srcs/docker-compose.yml"
docker compose -f srcs/docker-compose.yml ps
docker compose -f srcs/docker-compose.yml logs --tail=30
```

MariaDB must respond to its health check before WordPress starts. NGINX waits for the WordPress configuration file. The local site uses a self-signed certificate at `https://rammisse.42.fr`.

### Stop the stack

```sh
docker compose -f srcs/docker-compose.yml down
```

This keeps the site files and database on the host.

> [!WARNING]
> `make fclean` and `make re` can delete the project data directory and prune unused Docker resources across the host. Use `down` for a routine stop.

## Project description

The [service sources](srcs/requirements) include separate Dockerfiles, startup scripts and configuration files. Compose defines the network, health checks and storage.

| Design choice | Trade-off |
| --- | --- |
| Containers and virtual machines | Containers share the host kernel. A VM runs a guest OS with its own kernel. |
| Environment variables and Docker secrets | This local setup uses environment variables. File-based secrets let services read sensitive values from dedicated mounts. |
| Bridge and host networking | A bridge gives services their own network and DNS names. Host mode shares the host network namespace. |
| Docker volumes and bind mounts | Named volumes usually let Docker manage storage. Here the local volume driver binds each named volume to an explicit host directory. |

## Resources

- [Docker networking and internals](https://dev.to/piyushjajoo/how-docker-actually-works-a-deep-dive-into-the-internals-501d#9-networking-internals)
- [Video reference 1](https://www.youtube.com/watch?v=eGz9DS-aIeY) · [Video reference 2](https://www.youtube.com/watch?v=bKFMS5C4CG0&t=426s)
- The author used AI to clarify how Docker interacts with the kernel. AI also assisted with organizing this guide.
