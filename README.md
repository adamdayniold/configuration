# Configuration

Ansible configuration for my personal DigitalOcean lab server. It installs
Docker on one Ubuntu droplet, sets up a host firewall, and starts a small web
app (Next.js and MongoDB behind nginx) with Docker Compose. The server itself
is created by a separate Terraform repo (see below).

## What it configures

Defined in the role [`roles/server_setup`](roles/server_setup), run by
[`site.yaml`](site.yaml) on hosts in the group `tag_crud_mongodb`:

- **Firewall (UFW):** allow SSH (22), HTTP (80) and HTTPS (443), deny the rest
- **Docker:** installs `docker.io` and the Compose plugin, starts the service
- **App files:** copies the Compose files and an nginx config template to
  `/opt/crud-mongodb`, and writes a `.env` file (mode 0600) with the settings
  and database passwords
- **Start:** pulls images and starts the stack with `docker compose`:
  nginx on port 80 in front of the app container, plus MongoDB

The app image comes from Docker Hub (`adamdayniold/crud-mongodb`). The app's
source code is not in this repo.

## Prerequisites

- Ansible (`ansible-core` 2.21; the version I ran the checks with)
- Collections: `community.general`, `community.docker`
  (and `digitalocean.cloud` plus the Python package `pydo` only if you use the
  dynamic inventory)
- A target server: Ubuntu 24.04 with root SSH access using your key
  (my server comes from the `infrastructure` repo)

```bash
pipx install ansible-core
pipx install ansible-lint
ansible-galaxy collection install community.general community.docker
```

## How to run it

Secrets are read from environment variables, never from files in the repo:

```bash
export MONGODB_PASSWORD="<choose a password>"
export MONGODB_ADMINPASSWORD="<choose a password>"

cp inventory/hosts.example.ini inventory/hosts.ini   # then put your server's IP in it
ansible-playbook -i inventory/hosts.ini site.yaml
```

`inventory/hosts.ini` is ignored by git. To check the code without touching any
server:

```bash
ansible-playbook -i inventory/hosts.example.ini --syntax-check site.yaml
ansible-lint
```

## GitHub Actions

The deploy workflow, `deploy-app.yaml`, is **manual only** (`workflow_dispatch`).
It looks up the droplet tagged `crud-mongodb` through the DigitalOcean API, writes a temporary
inventory, and runs the playbook. It needs these repository secrets:
`DIGITALOCEAN_TOKEN`, `DROPLET_SSH_PRIVATE_KEY`, `MONGODB_PASSWORD`,
`MONGODB_ADMINPASSWORD`.

A second workflow, `ansible-lint.yaml`, runs `ansible-playbook --syntax-check` and `ansible-lint`
on every push and pull request. It needs no secrets and never touches a server.

## Related repo

The server and its firewall are created with Terraform in
[infrastructure](https://github.com/adamdayniold/infrastructure).

## Limits

- Personal lab, **not production**. One server, no high availability, backups
  or monitoring.
- I last ran this successfully in September 2026. Since then I moved the DB
  passwords to environment variables, fixed the droplet tag lookup and cleaned
  up the code. **I have not run those changes against a server.** Only
  `ansible-playbook --syntax-check` and `ansible-lint` have been run on them.
- HTTPS is not set up: port 443 is open, but nginx only listens on port 80.
- Connects as root, and `host_key_checking` is turned off in `ansible.cfg`.
- Docker publishes more ports on the host than nginx alone (the app on 3000,
  MongoDB on 27017). I rely on the DigitalOcean firewall to block them. Untested.
- MongoDB reads its initial password only when its data volume is first
  created. Changing the secret later does not change the database password.
- The dynamic inventory (`inventory/digitalocean.yml`) is for local use and is
  untested; the workflow does not use it.
- No automated tests beyond syntax check and lint.

## Decisions

- Secrets come from environment variables and GitHub secrets, so there is no
  Vault password to store or lose.
- `roles/server_setup/files/` is excluded from `ansible-lint`: those are
  Docker Compose files that use the Compose-only `!reset` tag.
- The dynamic inventory file ends in `.yml` because the DigitalOcean plugin
  refuses `.yaml`.
- The workflow fails if no droplet has the expected tag, instead of falling
  back to the first droplet in the account.
- The deploy workflow is manual only, so nothing changes a server by accident.
- The example inventory uses `203.0.113.10`, an address reserved for documentation.

Licensed under the MIT License. See [LICENSE](LICENSE).
