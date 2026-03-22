# Odoo-on-Docker

Odoo is an open-source ERP platform offering integrated apps like sales, accounting, inventory, and CRM. Deployed with Docker, it runs in containers for easy setup, scalability, portability, and consistent environments across development and production.

This repository runs **Odoo 17** with **PostgreSQL 15** via Docker Compose.

## Requirements

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) (v1 `docker-compose` or v2 `docker compose`)

## Quick start

1. **Create the PostgreSQL password file** (not in Git; see `.gitignore`):

   ```bash
   openssl rand -hex 24 | tr -d '\n' > odoo_pg_pass
   chmod 444 odoo_pg_pass
   ```

   Compose mounts this file as the secret `postgresql_password`. The Odoo image runs as a non-root user, so the file must be readable by others on the host (for example `444`). Using `600` often causes `Permission denied` on `/run/secrets/postgresql_password`.

2. **Config directory ownership** (only if Compose fails to write config or you see `couldn't write the config file`):

   The `web` service runs as UID **101** (`odoo` in the image). If `./config` was created as root, fix ownership from a container (no host `sudo` required):

   ```bash
   docker run --rm -v "$(pwd)/config:/cfg" alpine chown -R 101:101 /cfg
   ```

3. **Start the stack**

   ```bash
   docker-compose up -d
   ```

4. Open [http://localhost:8069](http://localhost:8069) and use **Manage databases** to create your first Odoo database.

## Configuration

| Path | Purpose |
|------|---------|
| `docker-compose.yaml` | Services, ports, volumes, secrets |
| `config/odoo.conf` | Odoo options (master password, DB host, addons path) |
| `addons/` | Custom modules mounted at `/mnt/extra-addons` |
| `odoo_pg_pass` | Single-line PostgreSQL password for user `odoo` (secret file) |

### Master password (Database Manager)

`config/odoo.conf` sets `admin_passwd`. The default in this repo is **`dev_master_password`** for local development. Use that value when the database manager asks for the **master password** (create, duplicate, drop, or backup databases). **Change it before any real deployment.**

### Creating an Odoo database

- **Database name:** Do **not** use `postgres`. PostgreSQL already has a database named `postgres` (`POSTGRES_DB` in Compose). Pick another name, for example `odoo` or `mycompany`.
- **Master password:** Must match `admin_passwd` in `config/odoo.conf`.
- **Email / password:** Your first Odoo login (application user), not the Postgres secret.

### Secrets and PostgreSQL

The same secret file is mounted for both services as `/run/secrets/postgresql_password`:

- Postgres uses `POSTGRES_PASSWORD_FILE`.
- Odoo reads the password via `PASSWORD_FILE` in Compose; the official entrypoint passes it as `db_password` unless overridden in `odoo.conf`.

## Useful commands

```bash
docker-compose up -d          # Start in background
docker-compose logs -f web    # Follow Odoo logs
docker-compose down           # Stop containers (volumes kept)
docker-compose down -v        # Stop and remove named volumes (wipes DB and Odoo filestore)
```

## Production notes

- Replace `admin_passwd` and store `odoo_pg_pass` securely; restrict who can read host files.
- Use HTTPS, strong passwords, and regular backups of the Postgres volume and Odoo data volume.
- Review [Odoo deployment documentation](https://www.odoo.com/documentation/17.0/administration.html) for hardening and scaling.
