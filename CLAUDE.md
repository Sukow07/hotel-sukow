# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Hotel management system built on **Odoo 18 Community** (Python 3.12) running in Docker. Custom logic lives in `addons/` (mounted into the container at `/mnt/extra-addons`). Currently no custom modules exist yet — `addons/` is empty; everything starts from the stock Odoo 18 image plus PostgreSQL 16.

## Commands

```bash
# Start all services (Odoo at http://localhost:8069, DB postgres:16)
docker compose up -d

# Stop services (keep data volumes)
docker compose down

# Fresh start (DESTROYS db-data and odoo-data volumes)
docker compose down -v

# View logs
docker compose logs -f odoo
docker compose logs -f db

# Restart Odoo only (picks up new addon code after upgrade)
docker compose restart odoo

# Open Odoo Python shell (interactive ORM access)
docker compose exec odoo odoo shell

# Upgrade/install a custom module and restart
docker compose exec odoo odoo -u <module_name> --stop-after-init

# Run tests for a module (must have tests enabled)
docker compose exec odoo odoo -i <module_name> --test-enable --stop-after-init
# Single test class/method: --test-tags /<module>:<TestClass>.<test_method>
```

## Architecture

- `docker-compose.yml` defines two services:
  - `db`: `postgres:16`, DB `postgres`, user/pass `odoo`/`odoo`, volume `db-data`
  - `odoo`: `odoo:18.0`, depends on `db`, port `8069:8069`, env `HOST=db USER=odoo PASSWORD=odoo`, volumes `odoo-data` (`/var/lib/odoo`) and `./addons:/mnt/extra-addons`
- Custom modules go in `addons/<module_name>/` following standard Odoo structure (`__manifest__.py`, `models/`, `views/`, `security/`, `tests/`).

## Project Rules

- Language of labels and error messages: **Bahasa Indonesia**.
- Business rules (validasi, hitungan) belong in **models** (`@api.constrains`, methods, computed fields) — never in views or JavaScript.
- Money in Rupiah uses `fields.Monetary`, never `Float`.
- Every new business rule must have a test in `addons/<module>/tests/`.
- Never modify stock Odoo modules; extend with `_inherit`.
- **Before writing code, explain the plan and wait for approval.**
