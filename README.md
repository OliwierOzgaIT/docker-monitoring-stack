# Docker Monitoring Stack

Host monitoring with Prometheus, Grafana and Node Exporter, started with one `docker compose` command. Node Exporter exposes CPU, memory, disk and network metrics, Prometheus collects them every 15 seconds and Grafana shows them on a dashboard.

![Prometheus targets page with both targets UP](screenshots/screenshot-prometheus-targets.png)

## How it works

- `docker-compose.yml` starts three containers on their own bridge network called `monitoring`: Prometheus 3.13.7 (long term support), Node Exporter 1.13.1 and Grafana 13.4.0. Image versions are pinned.
- `prometheus/prometheus.yml` tells Prometheus to scrape itself and `node-exporter:9100`.
- `grafana/provisioning/` adds the Prometheus data source automatically and tells Grafana where to look for dashboards.
- Prometheus data and Grafana settings live in named volumes, so they survive a restart.
- Prometheus and Grafana are published only on `127.0.0.1`. Node Exporter has no port on the computer, only Prometheus reads it inside the Docker network.
- The Grafana admin password is random and lives only in a `.env` file that is not committed.

## Run it

You need Docker with the Compose plugin.

Git Bash or Linux:

```bash
git clone https://github.com/OliwierOzgaIT/docker-monitoring-stack.git
cd docker-monitoring-stack
printf 'GRAFANA_USER=admin\nGRAFANA_PASSWORD=%s\n' "$(openssl rand -hex 16)" > .env
docker compose up -d
```

PowerShell:

```powershell
git clone https://github.com/OliwierOzgaIT/docker-monitoring-stack.git
cd docker-monitoring-stack
$b = [byte[]]::new(16); [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b)
$p = -join ($b | ForEach-Object { $_.ToString('x2') })
"GRAFANA_USER=admin`nGRAFANA_PASSWORD=$p`n" | Set-Content .env -NoNewline -Encoding ascii; Remove-Variable b, p
docker compose up -d
```

The `printf` line, or the three PowerShell lines after `cd`, write a random 32-character password to `.env` and do not print it. Without a password in `.env`, `docker compose` stops with an error instead of starting Grafana with the default `admin` / `admin`.

| Service | Address |
|---|---|
| Prometheus | http://localhost:9090 |
| Prometheus targets (Node Exporter should be UP) | http://localhost:9090/targets |
| Grafana | http://localhost:3000, user `admin`, password from `.env` |

To see the Grafana password, open `.env` in an editor, or run `cat .env` (Git Bash, Linux) or `Get-Content .env` (PowerShell). Grafana saves the password in its volume on the first start. If you change `.env` later, the old password stays until you remove the volume with `docker compose down -v`, which also deletes the metrics and Grafana settings.

The dashboard JSON is not stored in this repo. To get the same view, download the "Node Exporter Full" dashboard (ID 1860) from grafana.com into `grafana/provisioning/dashboards/` and restart Grafana, or import ID 1860 in the Grafana UI.

Stop it with `docker compose down`. Add `-v` to delete the stored data too.

## Security choices

This is a home lab, not a certified or audited system. I used CIS Controls v8.1, NIST CSF 2.0 and ISO/IEC 27001:2022 (Annex A) as a checklist, starting with basic cyber hygiene (CIS IG1). Grafana is a web panel with a login, so I also used the OWASP Top 10:2025. In NIST terms the stack itself is a Detect tool, and the changes below are about Protect.

| What I did | Why this way | Based on |
|---|---|---|
| Random 32-character Grafana admin password, only in `.env`, written by a command that does not print it | The old `.env.example` had `change-me`: anyone can read it in the repo, and it still works if you forget to change it | CIS 5.2, NIST PR.AA-01, ISO A.5.17 |
| `docker compose` stops when the password is missing, and the compose file turns off sign up and anonymous access in Grafana | With an empty password Grafana quietly falls back to `admin` / `admin`, one of the first logins any scanner tries. Nobody should get in without a login, also not with a new account they made themselves | CIS 4.7, ISO A.8.9, OWASP A07:2025 |
| Grafana and Prometheus ports are published only on `127.0.0.1`, and Node Exporter has no port on the computer | Published on all addresses, they can be opened from other devices on the same network, and Prometheus and Node Exporter have no login at all | CIS 12.2, NIST PR.IR-01, ISO A.8.22 |
| Removed `--web.enable-lifecycle` from Prometheus | Nothing here uses it, and with it one POST to `/-/quit` from anyone who reaches the port stops Prometheus without a login | CIS 4.8, ISO A.8.9, OWASP A02:2025 |
| Supported versions with full numbers from the official images: Prometheus 3.13.7 LTS, Node Exporter 1.13.1, Grafana 13.4.0 | The 2023 versions no longer get security fixes, and `latest` could change under me without any trace in the repo | CIS 2.2, NIST PR.PS-02, ISO A.8.8 |
| Config files are mounted read-only | If someone gets into Grafana or Prometheus, they still cannot change the config files in this folder | CIS 3.3, NIST PR.AA-05, ISO A.8.3 |

**Not covered here:** a login and HTTPS for Prometheus and HTTPS for Grafana (both are published only on `127.0.0.1`, so the traffic stays on this computer), backups of the Prometheus and Grafana volumes, full host metrics (Node Exporter gets no host folders and no host network on purpose).

## Problems I ran into

- **Node Exporter showed as DOWN in Prometheus.** The scrape target said `node_exporter` with an underscore, but the service is called `node-exporter`. Docker DNS uses the exact service name.

  ![Wrong target hostname](screenshots/error-wrong-target-hostname.png)

- **Compose printed a warning on every command.** The `version:` field is obsolete in Compose v2, so I removed it.
- **Grafana said "Dashboard not found".** Provisioning only points to a folder; the dashboard JSON has to be in that folder.

  ![Dashboard not found in Grafana](screenshots/screenshot-grafana-dashboard.png)

## What I learned

- How containers find each other by service name on a user-defined network.
- How Prometheus targets and Grafana provisioning fit together.
- Keeping credentials out of the repository with a `.env` file.
