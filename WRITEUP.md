# Partner SE Technical Exercise: Write-up

## Summary

The application now runs on Chainguard Containers. A multi-stage build uses `cgr.dev/chainguard/python:latest-dev` to build and the shell-less `cgr.dev/chainguard/python:latest` to run. Every Python dependency is installed from Chainguard Libraries only, with no PyPI fallback. `docker compose up --build` is still the single command to run it locally.

The OS layer is now **Wolfi**, Chainguard's open-source, container-first Linux "undistro," instead of Debian. Wolfi is glibc-based, so standard Python wheels work. Every package is built from source and rebuilt continuously as fixes land, which is why the runtime image is so small and clean.

| | Before | After |
|---|---|---|
| Base image | `python:3.11-slim` (Debian 13 trixie) | `cgr.dev/chainguard/python:latest` (Wolfi) |
| Image size | 376 MB | **151 MB** |
| OS packages | 115 (dpkg) | **30** (apk) |
| Shell / package manager in runtime | Yes (`sh`, `apt`) plus `curl`, `vim`, `netcat` | **None** |
| Runtime user | `root` (uid 0) | **`65532` (nonroot)** |
| App server | Flask dev server, `debug=True` | **gunicorn** (2 workers) |
| Python package source | PyPI | **Chainguard Libraries** (`libraries.cgr.dev`) |
| Python | 3.11 | 3.15 (`latest`) |

The app is verified working: the page loads, `/healthz` returns `ok`, and creating and deleting a todo round-trips through Postgres.

```
% curl localhost:8000/healthz
{"status":"ok"}
```

---

## What I changed

**`app/Dockerfile`**
1. Replaced `python:3.11-slim` with Chainguard Python images in a **multi-stage build**.
   - The `-dev` stage, which has a shell and pip, creates a virtualenv and installs dependencies.
   - Only `/app`, including the venv, is copied into the minimal runtime image.
   - `pip` is uninstalled from the venv at the end of the build stage, so the runtime image has no package manager at the OS or Python level.
2. Removed the `apt-get install curl vim netcat-traditional` layer.
3. Passed Chainguard Libraries credentials with a **BuildKit secret mount**, a `.netrc` mounted only for the `pip install` step.
4. Replaced `entrypoint.sh` and `python app.py` with an exec-form start command:
   - `ENTRYPOINT ["/app/venv/bin/gunicorn"]`
   - `CMD ["--bind", "0.0.0.0:8000", "--workers", "2", "app:app"]`
   - Deleted `entrypoint.sh`, which is no longer used.
5. Removed `FLASK_APP` and `FLASK_ENV=development`.

**`app/requirements.txt`**
1. Added `--index-url https://libraries.cgr.dev/python/simple/` with no `--extra-index-url`, so packages come from Chainguard Libraries only.
2. Pinned `SQLAlchemy==2.1.8`. It was previously an unpinned transitive dependency.
3. Replaced `psycopg2-binary==2.9.9` with `pg8000==1.31.5`, a pure-Python Postgres driver.
4. Removed `requests` and `humanize`. Neither is imported anywhere in the app.

**`docker-compose.yml`**
1. Wired the `.netrc` into the build as a Compose build secret (`build.secrets` plus top-level `secrets:`).
2. Set `DATABASE_URL` to `postgresql+pg8000://…` so SQLAlchemy uses the new driver explicitly.
3. Disabled the `./app:/app` bind mount on `web`.
4. Moved the database credentials and `SECRET_KEY` out of `docker-compose.yml` into a gitignored `.env`, loaded with `env_file:`.
   - Updated `.env.example` as the template, with placeholder values only.
   - The local `.env` keeps the development Postgres password and gets a randomly generated `SECRET_KEY`.
5. Stopped publishing Postgres port `5432` to the host. `web` reaches the database over the Compose network as `db:5432`.

**Repo**
- Added `.gitignore` for `.netrc`, `.env` and `*.BAK`.

---

## Why I changed it

- **Removing unused dependencies.**
  - I asked Claude to audit every package in `requirements.txt` against the code.
  - `requests` and `humanize` aren't imported anywhere in `app.py`, the templates or the scripts, so I removed them.
  - `requests` also pulls in `urllib3`, `idna`, `charset-normalizer` and `certifi`, so those two lines accounted for six installed packages.
- **Chainguard base images on Wolfi.**
  - Chainguard images are built on Wolfi, Chainguard's container-first Linux "undistro." It's glibc-based, so standard Python wheels work.
  - Every package is built from source and rebuilt continuously as fixes land, unlike Debian's fixed-release cadence, backed by a CVE remediation SLA. Images ship with an SBOM and signatures.
  - The runtime image contains the Python runtime and little else: 30 packages, no shell, no package manager. The Debian base brought 115 packages and a full userland the app never uses.
- **Multi-stage build.** Build tooling (pip, a shell, headers) is needed to install dependencies, not to run the app. Splitting the stages keeps those tools out of what gets deployed.
- **Chainguard Libraries only.**
  - PyPI packages are uploaded by whoever controls the publishing account, so a compromised maintainer account or a malicious upload flows straight into the build.
  - Chainguard Libraries are built from source by Chainguard.
  - Leaving out the PyPI fallback means a missing package fails the build instead of quietly coming from the public index.
- **Secret mount for credentials.** This is Chainguard's documented pattern. The token is never written to an image layer or the image history, and it never appears in `ARG`, `ENV` or the repo.
- **gunicorn instead of the Flask dev server.**
  - The starter ran Flask's development server with `debug=True` on `0.0.0.0`, which exposes the Werkzeug debugger, an interactive code-execution console.
  - gunicorn was already in `requirements.txt` but unused.
  - It's a production WSGI server and works without a shell.
  - That made `entrypoint.sh` dead code. It was a `#!/bin/sh` script, so it couldn't have run on the shell-less Chainguard runtime anyway, and I deleted it.
- **Pinning SQLAlchemy.**
  - The unmodified starter app failed on first run: `ModuleNotFoundError: No module named 'psycopg'`.
  - The unpinned SQLAlchemy had moved to 2.1, which changed the default Postgres driver for a plain `postgresql://` URL.
  - Nothing in the repo changed; an upstream release broke it.
- **pg8000.**
  - `python:latest` is Python 3.15.
  - I checked the Chainguard index: no native Postgres driver (psycopg2, psycopg2-binary, psycopg-binary) had Python 3.15 wheels yet, so pip fell back to compiling from source and failed.
  - pg8000 is pure Python and is available from Chainguard Libraries. It works on any Python version and needs no compiler or `libpq` in either image.
- **Credentials out of Compose.**
  - The starter hard-coded the Postgres password and `SECRET_KEY` in `docker-compose.yml`, which is committed to a public repo.
  - The repo already shipped a `.env.example`, so the intended pattern was clearly a local, uncommitted `.env`.
  - A `.env` is the right tool for a local developer machine. In a production deployment, the same values would come from a secrets manager instead (see next steps).
- **Not publishing Postgres to the host.**
  - `ports: "5432:5432"` bound Postgres to all host interfaces (`0.0.0.0`), with a default password, on top of the internal Compose network the app actually uses.
  - The app only needs the internal path, the Compose equivalent of a Kubernetes ClusterIP service.
  - A developer who wants local `psql` access can use `"127.0.0.1:5432:5432"` instead, which publishes on localhost only.
- **Bind mount.**
  - The original mount was harmless because pip installed into the system Python, outside `/app`.
  - With the venv now built inside `/app`, mounting the host's `./app` over it hid the installed dependencies, and gunicorn couldn't start.
  - More importantly, it meant the container ran files from the laptop rather than the image that was built.

---

## Risks or issues reduced

- **OS vulnerability exposure.** The base moved from Debian (115 packages; Docker Hub reports 15 vulnerabilities for `python:3.11-slim`) to a 30-package Wolfi runtime.
- **Post-compromise tooling.** With no shell, no package manager (neither `apt` nor `pip`), and no `curl` or `netcat`, an attacker who gains code execution has far less to work with, and can't install new packages into the running container.
- **Remote code execution through the debugger.** The Werkzeug debugger is no longer present.
- **Privilege.** The container runs as nonroot (UID 65532) instead of root, which limits the impact of an app compromise or container escape.
- **Dependency supply chain.** Python packages come from Chainguard's source-built index instead of public PyPI.
- **Dependency footprint.** Six fewer Python packages in the image (24 → 18) (`requests` and `humanize` plus their transitive dependencies). Each is code that can carry a CVE or be a supply chain target; `requests` and `urllib3` have both had CVEs in recent years.
- **Dependency drift.** SQLAlchemy is pinned, so the build no longer breaks or changes when an upstream release lands.
- **Credential leakage.**
  - The Libraries token stays out of image layers, the build history and the repo.
  - While working, I found a copy of `.netrc` in the repo root of this **public** fork before anything was committed. It's now removed and covered by `.gitignore`.
- **Database network exposure.** Postgres is no longer reachable from the host or the LAN, only from containers on the project network.
- **Secrets in source control.** No credentials remain in committed files. The real values live in a gitignored `.env`, and `.env.example` documents what's needed.
- **Build/run mismatch.** With the bind mount disabled, the container runs exactly the image that was built from Chainguard sources.

---

## Tradeoffs I made

- **`latest` means Python 3.15.** Only the `latest` tag is available to me, so I went from 3.11 to 3.15. That is what forced the driver change. In a customer environment I'd pin a specific version stream rather than float on `latest`.
- **pg8000 instead of compiling psycopg2.**
  - Compiling psycopg2 would have meant running the build stage as root, adding Postgres headers and a compiler, and copying `libpq` into the runtime image.
  - pg8000 is slower than a C driver, but that doesn't matter for this app, and it keeps both images simpler.
- **Production parity instead of hot reload.** Disabling the bind mount means code changes need a rebuild (`docker compose up --build`). I chose to run exactly the built artifact. If the team wants hot reload back, a dev-only `docker-compose.override.yml` can add it without touching the hardened image.
- **Strict Libraries-only resolution.** Any package or version Chainguard hasn't built blocks the build. For example, Chainguard's newest SQLAlchemy was 2.1.8 while PyPI had 2.1.10. That's the cost of provenance, and I think it's the right default.
- **No shell in the runtime.** Debugging uses `docker debug`, a `-dev` variant or logs, not `docker exec sh`.
- **Scope kept to the app container.** I left the `postgres:15` image as it was, to stay within the timebox and the stated scope ("migrate the application container"), even though Chainguard publishes a Postgres image.

---

## What I'd do next in a real customer engagement

### My recommendations

1. **Move Postgres to Chainguard's Postgres image** ([`cgr.dev/chainguard/postgres`](https://images.chainguard.dev/directory/image/postgres/overview)). I confirmed it exists before starting. It gives the database tier the same minimal, low-CVE, signed base as the app, and it's the obvious next container to migrate.
2. **Move credentials into a real secrets manager** (Vault, AWS Secrets Manager or Kubernetes Secrets) for any shared or deployed environment. A gitignored `.env` is right for local development, but it doesn't belong beyond a developer's laptop.
   - While moving secrets, clean up `SECRET_KEY`: it's set but isn't used anywhere in `app.py` today, so either remove it or wire it into Flask properly before it's stored and rotated like a real secret. *(Claude flagged that it's unused.)*

### Additional recommendations suggested by AI (Claude)

These came from Claude. I reviewed them and agree they're the right follow-ons, but they're deeper supply-chain and shift-left practices than I would have proposed on my own.

1. **Pin a version stream and digests.** Choose a Python version that matches the customer's native-dependency wheels (for example 3.13 or 3.14), and pin images by digest so builds are reproducible.
2. **Lock transitive dependencies with hashes.** Generate a full lockfile (`pip-compile --generate-hashes` or `uv`), then run `chainctl libraries update-hashes` so hashes match Chainguard's rebuilds.
3. **Evaluate the remediated index** (`libraries.cgr.dev/python-remediated/`) for CVE-patched builds of versions the customer can't upgrade yet.
4. **Verify provenance in CI and at deploy:**
   - `chainctl libraries verify` on the built venv;
   - `cosign verify` on the base images;
   - an admission policy (Sigstore policy-controller or Kyverno) so only signed Chainguard images run.
5. **Organization-wide enforcement.**
    - Route all Python installs through a repository manager (Artifactory or Nexus) that proxies Chainguard Libraries.
    - Use short-lived, per-pipeline pull tokens.

    This is a natural place for a partner's services team to own the rollout.

---

## AI tool usage

**Tool:** Claude (Claude Code, the Opus model), used as a pair-troubleshooter and note-taker throughout. I made every decision about what to change. Claude ran diagnostic commands (Chainguard index queries, image inspection, smoke tests), and drafted this write-up from my working notes.

**Where I used it:**

- **Diagnosing errors.**
  - The `psycopg` crash. My first instinct was to add the `psycopg` package the error asked for. Claude pointed out the root cause was the unpinned SQLAlchemy changing its default driver, so the fix was a pin, not a second driver.
  - The pip 401: my `.netrc` was in the wrong format.
  - The `ENTRYPOINT` conflict with the Chainguard python image's default interpreter entrypoint.
  - The bind mount hiding the venv.
- **Docs lookup.** Finding the relevant Chainguard Libraries pages (index URLs, the container build secret-mount pattern, `chainctl libraries verify`).
- **Dependency audit.** I checked whether every package in `requirements.txt` was needed, using Claude to audit them against the code. It found `requests` and `humanize` unused, and I removed them.
- **Index inspection.** Querying the Chainguard Libraries index to see which wheels existed for Python 3.15.
- **Notes and write-up.** Keeping running notes as I worked, then drafting this write-up from them. I reviewed and edited the result.

**Suggestions from Claude that I accepted after reviewing the reasoning:**
- Replacing the Flask dev server with gunicorn, dropping `FLASK_APP` and `FLASK_ENV`, and deleting the now-unused `entrypoint.sh`.
- Switching to `pg8000` after seeing there were no Python 3.15 wheels for the native drivers.
- Keeping SQLAlchemy pinned but moving the pin to 2.1.8 once the driver choice made 2.0 unnecessary.
- Removing the published Postgres port, and offering the `127.0.0.1` binding as the developer option.
- Uninstalling `pip` from the runtime venv. `python -m venv` had put pip into the venv, so it was still in the runtime image after the move to Chainguard, where it would have let an attacker install packages into the running container. It follows the "no build tools at runtime" principle. It's defense in depth, not a hard guarantee; in production I'd pair it with a read-only root filesystem and egress controls.
- Disabling the bind mount. I treated this as a deliberate tradeoff rather than a requirement.

**Suggestions I rejected:**
- Installing grype and syft locally for before/after CVE scans. The exercise is a migration to Chainguard images, which publish their own SBOMs and vulnerability data, so I used the published "before" figure instead.

**How I told AI suggestions apart from my own judgment:** I tagged each AI-suggested change in my working notes as it happened. Where Claude proposed something, I asked why it was needed, and whether it was required or a judgment call, before accepting it.
