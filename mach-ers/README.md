# MACH ERS – Ansible installation

Installs MACH Process Engine (CIB seven Run) and MACH E-Rechnung Service (ERS) on Apache Tomcat with the MACH extension package.
References: `MACH_ERS-*-IBH.pdf`, `MACH-Process-Engine-*-IBH.pdf` (in the vendor directories).

All services use plain HTTP; no key- or truststores are deployed.

## Requirements

- Target: RHEL 9 (systemd ≥ 240)
- Control node: Ansible with `ansible.builtin` only
- Process Engine database created by the DBA (PE IBH ch. 2.5.1, scripts in `configuration/sql/create`)
- meinERP web services and BIS reachable from the ERS host

## Layout

| Path | Purpose |
| --- | --- |
| `install-mach-ers.yml` | Playbook |
| `inventory.ini` | Hosts: groups `process_engine` and `mach_ers` (may be the same host) |
| `group_vars/all/vars.yml` | Settings |
| `group_vars/all/vault.yml` | Secrets (create from `vault.example.yml`) |
| `templates/` | `er-service.yml`, PE `production.yml`, systemd units |
| `<any>/` | Vendor packages: ERS (`mach_base/…`) and Process Engine (`cibseven-bpm-run*.zip`) |
| `files/` | User-provided files (see below) |

Vendor packages are found by file name anywhere below the playbook directory, so their directory names don't matter. Each must exist exactly once.

## Preparation

1. Provide files:

   | Directory | File |
   | --- | --- |
   | `files/tomcat/` | `apache-tomcat-11.0.x.tar.gz` |
   | `files/mach-extension/` | `apache-tomcat-<version>.<build>-MACH_Erweiterung.zip` (optional, recommended) |
   | `files/jdbc/` | JDBC driver(s) for the PE database (`*.jar`) |

2. Edit `group_vars/all/vars.yml`: database URL/driver/user, meinERP and BIS URLs, users, tenant and group values.
3. Create and encrypt secrets:
   ```sh
   cp vault.example.yml group_vars/all/vault.yml
   vi group_vars/all/vault.yml
   ansible-vault encrypt group_vars/all/vault.yml
   ```
4. Add target hosts to `inventory.ini`.

## Usage

```sh
ansible-playbook -i inventory.ini install-mach-ers.yml --ask-vault-pass
```

| Tag | Does |
| --- | --- |
| `pe` | JDK 21, locale, `machpe` user, CIB seven Run in `pe_home`, JDBC driver, `production.yml`, systemd service `pe_service_name` |
| `tomcat` | JDK 21, locale, `tomcat` user, Tomcat in `catalina_home`, CATALINA_BASE in `catalina_base`, systemd service `tomcat_service_name` |
| `ers` | WAR, `mach-ers.xml`, `er-service.yml`, mappings, logback |

File discovery and settings validation always run first and fail if a required file is missing or ambiguous or a setting is invalid.

### Directories and service names

Set in `group_vars/all/vars.yml`:

| Variable | Default | Purpose |
| --- | --- | --- |
| `install_root` | `/opt/mach` | Common MACH root for the three directories below |
| `pe_home` | `<install_root>/process-engine/cibseven-bpm-run` | Process Engine installation |
| `catalina_home` | `<install_root>/tomcat` | Tomcat distribution (CATALINA_HOME) |
| `catalina_base` | `<install_root>/mach_base` | Tomcat instance with ERS (CATALINA_BASE) |
| `pe_service_name` | `mach-process-engine` | systemd service of the Process Engine |
| `tomcat_service_name` | `mach-tomcat` | systemd service of Tomcat / ERS |

Rules (checked before anything is installed): absolute paths without spaces, `..` or trailing `/`, not a top-level directory (e.g. `/opt`), `catalina_home` ≠ `catalina_base`; service names only letters, digits, `-`, `_`, `.`, and distinct.
Override per run with `-e`, e.g. `-e install_root=/srv/mach -e tomcat_service_name=ers-tomcat`.

Changing a value after installation installs to the new location/name; the old directory and service are not removed. Stop, disable and delete them manually.

### MACH extension package (optional)

| Extension zip | CATALINA_BASE setup |
| --- | --- |
| present | MACH extension: hardened `server.xml`, `mach-tomcat.env`, service via `mach-service.sh` (ERS IBH ch. 4) |
| absent | Stock Tomcat `conf/` copied to CATALINA_BASE, HTTP port set, shutdown port disabled, own systemd unit (`templates/tomcat.service.j2`) |

Without the extension the MACH hardening (ERS IBH ch. 5.3.7: hidden server info, no stack traces, `autoDeploy=false`, ...) is **not** applied. Use it for production.
To switch later, remove CATALINA_BASE and the Tomcat unit file, then re-run with `--tags tomcat,ers`.

## Ports

| Service | Port | URL |
| --- | --- | --- |
| Process Engine | 8090 | `http://<host>:8090/webapp/` |
| Tomcat / ERS | 8080 | `http://<host>:8080/mach-ers/actuator/health` |

## Verification

Examples use the default names and paths.

The playbook waits for the PE port and then polls the ERS health check; it fails unless the status is `UP` (HTTP 200).
HTTP 503 means ERS runs but a connected system (PE, meinERP, BIS) is unreachable or rejects the login.

```sh
systemctl status mach-process-engine mach-tomcat
curl -u <user> http://localhost:8080/mach-ers/actuator/health
```

Logs: `/opt/mach/process-engine/cibseven-bpm-run/logs/cibseven-run.log`, `/opt/mach/mach_base/logs/er-service.log`, `journalctl -u <service>`.

## Notes

- ERS connects to the PE with the PE admin user (`pe_admin_user`) by default; it has all required authorizations.
- Not automated (do in the CIB seven UI, ERS IBH ch. 7.3.2): global READ authorization for `*` and a business user for error tasks (`ers_pe_task_assignee`).
- HTTPS targets (meinERP, BIS) are verified against the JVM default truststore.
- Plain HTTP transmits credentials unencrypted; restrict access to trusted networks or put a TLS-terminating proxy in front (then set `pe_secure_cookie: true`).
- `production.yml`, `er-service.yml` and `mach-tomcat.env` contain plaintext passwords; they are readable only by root and the service account.
- Re-runs are idempotent; archives are unpacked only once.
