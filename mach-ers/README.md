# MACH ERS 2.1.1 – Ansible installation

Installs Apache Tomcat with the MACH extension package and deploys MACH E-Rechnung Service (ERS) 2.1.1.
Reference: `MACH_ERS-2.1.1-IBH.pdf`.

## Requirements

- Target: RHEL 9 (systemd ≥ 240; RHEL 8 is not supported)
- Control node: Ansible with `ansible.builtin` only
- MACH Process Engine, meinERP web services and BIS reachable from the target

## Layout

| Path | Purpose |
| --- | --- |
| `install-mach-ers.yml` | Playbook |
| `inventory.ini` | Example inventory (group `mach_ers`) |
| `group_vars/mach_ers/vars.yml` | Non-secret settings |
| `group_vars/mach_ers/vault.yml` | Secrets (create from `vault.example.yml`) |
| `templates/er-service.yml.j2` | ERS configuration template |
| `mach_base/` | Delivered ERS package (WAR, context descriptor, configs) |
| `files/` | Archives and keystores you provide (see below) |

## Preparation

1. Place in `files/` (or adjust paths in `vars.yml`):
   - `apache-tomcat-11.0.x.tar.gz`
   - `apache-tomcat-<version>.<build>-MACH_Erweiterung.zip`
   - `keystore.p12` – HTTPS connector keystore
   - `ers-truststore.p12` – certificates of Process Engine, meinERP, BIS
   - `ers-keystore.p12` – only if a remote side requires mTLS (set `ers_keystore_src`)
2. Edit `group_vars/mach_ers/vars.yml`: replace all `*.example` hosts, users, tenant and group values.
3. Create and encrypt secrets:
   ```sh
   cp vault.example.yml group_vars/mach_ers/vault.yml
   vi group_vars/mach_ers/vault.yml
   ansible-vault encrypt group_vars/mach_ers/vault.yml
   ```
4. Add target hosts to `inventory.ini`.

## Usage

```sh
ansible-playbook -i inventory.ini install-mach-ers.yml --ask-vault-pass
```

Run a single part with `--tags tomcat` or `--tags ers`.

| Tag | Does (IBH chapter) |
| --- | --- |
| `tomcat` | JDK 21, `de_DE.UTF-8` locale, `tomcat` user, Tomcat + MACH extension, `mach-tomcat.env`, HTTPS keystore, systemd service (ch. 3–4) |
| `ers` | WAR, `mach-ers.xml`, `er-service.yml`, mappings, logback, truststore/keystore (ch. 7.5, 8) |

Both tags start the service and run the health check at the end.

## Verification

The playbook polls `https://<fqdn>:8443/mach-ers/actuator/health` and fails unless the status is `UP` (HTTP 200).
HTTP 503 means ERS is running but a connected system is unreachable or rejects the login – the failure message shows the details.

Manual check:

```sh
systemctl status mach-tomcat
curl -u <user> https://<host>:8443/mach-ers/actuator/health
```

Logs: `/opt/mach_base/logs/er-service.log`, `catalina.<date>.log`, `journalctl -t mach-tomcat`.

## Notes

- Re-runs are idempotent; Tomcat and the extension package are unpacked only once.
- Config changes trigger a Tomcat restart.
- `mach-tomcat.env` and `er-service.yml` contain plaintext passwords (required by MACH); they are `root:tomcat 0640`.
- Not covered: firewall rules (port 8443), Process Engine setup (history level, users), enabling meinERP web services.
- Update to a newer ERS version: follow IBH ch. 9.2 (replace WAR, adjust `docBase`, remove old WAR).
