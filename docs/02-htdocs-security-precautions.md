# Workspace Security Precautions — `htdocs` Co-Location

**Document Version**: 1.0  
**Phase**: Phase 1.2 — Project Overview  
**Workspace Path**: `C:\xampp2\htdocs\twm\School ERP Software`  
**Runtime Model**: Independent Node.js processes (Next.js, NestJS, BullMQ workers) — **NOT Apache or XAMPP**

---

## 1. Context & Decision

By explicit project decision, the repository remains located at:

`C:\xampp2\htdocs\twm\School ERP Software`

It must **not** be relocated, renamed, or deleted. Because `C:\xampp2\htdocs\` is XAMPP Apache's default public web root (`DocumentRoot`), strict operational and security precautions are mandatory to ensure Apache never exposes repository internals, environment secrets, or source code.

---

## 2. Independent Runtime Principle

1. **Zero Apache/PHP Execution**: The School ERP SaaS application (Next.js frontend, NestJS API, BullMQ workers) runs **exclusively on Node.js** on dedicated application ports (e.g., `127.0.0.1:3000`, `127.0.0.1:4000`), alongside PostgreSQL and Redis.
2. **No XAMPP Integration**: XAMPP's Apache, MySQL/MariaDB, and PHP runtimes are **not** part of the ERP architecture and must never be used to serve, proxy, or host this codebase during development or production.

---

## 3. Threat Model & Risks of `htdocs` Co-Location

If Apache in XAMPP is started while the repository resides inside `htdocs`, the following risks exist by default unless explicitly mitigated:

| Risk | Description | Potential Impact |
| :--- | :--- | :--- |
| **`.git` Directory Exposure** | Apache may serve `/.git/HEAD`, `/.git/config`, and `/.git/objects/` over HTTP. | Full reconstruction of commit history, local git metadata, and all tracked files. |
| **Secret & `.env` Leakage** | Future `.env`, `.env.local`, or local key files inside the workspace could be downloadable as plain text if Apache serves dotfiles or folders. | Compromise of local database credentials, JWT secrets, or test API tokens. |
| **Source & Documentation Exposure** | Architecture docs, backend NestJS code, database schemas, and `tests/` could be fetched via `http://localhost/twm/School%20ERP%20Software/...`. | Leakage of proprietary business logic, schema design, and internal security notes. |
| **Directory Listing** | Default Apache `Options +Indexes` allows browsing folder contents in a browser. | Complete visibility into repository layout and file names. |
| **LAN / External Reachability** | If Apache binds to `0.0.0.0:80` and Windows Firewall permits inbound traffic, devices on the same network could access `htdocs`. | Unauthorized local-network access to development files. |
| **File Locking / Symlink Friction** | Windows file indexers or Apache directory scans can interfere with pnpm symlinks and Turborepo build caches. | Intermittent `EPERM` or file-lock errors during builds/installs. |

---

## 4. Mandatory Security Precautions

All contributors and operators working in this environment must follow these precautions:

### 4.1 Keep XAMPP Apache Stopped (Primary Control)

- Do **not** run XAMPP's Apache service while working on or storing secrets in this repository unless strictly required for a separate legacy project.
- Verify no Apache process is listening on port `80` or `443` when testing or running local services.

### 4.2 Block HTTP Access in Apache Configuration (If Apache Must Ever Run)

If XAMPP Apache must be started for any unrelated project under `C:\xampp2\htdocs\`:

1. **Bind Apache to Loopback Only**: Configure `Listen 127.0.0.1:80` in XAMPP's `httpd.conf` so Apache is never reachable from external network interfaces.
2. **Explicitly Deny This Directory in `httpd.conf` / `httpd-vhosts.conf`**:
   Add an explicit block in Apache's main configuration (preferred over `.htaccess` because it cannot be bypassed by `AllowOverride None`):

   ```apache
   <Directory "C:/xampp2/htdocs/twm/School ERP Software">
       Require all denied
       AllowOverride None
       Options None
   </Directory>
   ```

3. **Verify Block Before Storing Secrets**: Confirm that `http://localhost/twm/School%20ERP%20Software/` and `http://localhost/twm/School%20ERP%20Software/.git/HEAD` return `403 Forbidden` (or connection refused when Apache is stopped).

### 4.3 Secrets, Credentials & Data Hygiene

- **No Hardcoded Secrets**: Never commit passwords, JWT secrets, API keys, or connection strings into source files or documentation.
- **Git-Ignored Environment Files**: Keep all `.env` and `.env.*` files (except sanitized `.env.example` templates) excluded via [`.gitignore`](../.gitignore).
- **Loopback-Only Dev Services**: Bind local Node.js servers (Next.js, NestJS), PostgreSQL, and Redis strictly to `127.0.0.1` (localhost) during development.
- **Synthetic Data Only**: Never place real student, parent, staff, or school PII in local databases, seed scripts, fixtures, or documentation.

### 4.4 Production Deployment Separation

- Production and staging deployments must **never** reside under an Apache `htdocs` or web-server document root.
- Deployments must use isolated Docker containers / Node.js runtime environments behind a hardened reverse proxy that routes only explicit public frontend/API endpoints and never exposes repository files or `.git`.

---

## 5. Pre-Runtime Verification Checklist

Before creating `.env` files, installing dependencies, or running Node.js services in future phases:

- [ ] Confirm XAMPP Apache is stopped **or** returns `403 Forbidden` for `/twm/School%20ERP%20Software/` and `/.git/HEAD`.
- [ ] Confirm local Node.js services bind to `127.0.0.1` only.
- [ ] Confirm `.env` files contain only local development / synthetic credentials and remain untracked by Git.
