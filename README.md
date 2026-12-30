# HomeLab

A self hosted homelab built on an old laptop running Debian 13. Everything runs in Docker and each push to `main` is checked and deployed automatically.

![Architecture diagram](docs/images/architecture.png)

## Stack

| Logo | Name | What it does |
|:---:|------|------|
| <img src="docs/logos/docker.png" width="32" alt="Docker"> | [Docker](https://docker.com) | Runs every service in a container |
| <img src="docs/logos/traefik.png" width="32" alt="Traefik"> | [Traefik](https://traefik.io) | Reverse proxy for the local domains |
| <img src="docs/logos/pi-hole.png" width="32" alt="Pi-hole"> | [Pi-hole](https://pi-hole.net) | DNS server with ad blocking |
| <img src="docs/logos/wireguard.png" width="32" alt="WireGuard"> | [WireGuard](https://www.wireguard.com) | VPN (not yet tested from outside my network) |
| <img src="docs/logos/prometheus.png" width="32" alt="Prometheus"> | [Prometheus](https://prometheus.io) | Collects metrics and checks alert rules |
| <img src="docs/logos/alertmanager.png" width="32" alt="Alertmanager"> | [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) | Sends alerts to Discord |
| <img src="docs/logos/grafana.png" width="32" alt="Grafana"> | [Grafana](https://grafana.com) | Dashboards |
| <img src="docs/logos/loki.png" width="32" alt="Loki"> | [Loki](https://grafana.com/oss/loki/) | Stores container logs for 7 days |
| <img src="docs/logos/alloy.png" width="32" alt="Alloy"> | [Alloy](https://grafana.com/docs/alloy/latest/) | Collects the logs and sends them to Loki |
| <img src="docs/logos/uptime-kuma.png" width="32" alt="Uptime Kuma"> | [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Checks that services are up |
| <img src="docs/logos/portainer.png" width="32" alt="Portainer"> | [Portainer](https://www.portainer.io) | Web interface for Docker |
| <img src="docs/logos/ansible.png" width="32" alt="Ansible"> | [Ansible](https://www.ansible.com) | Installs Docker on the server |
| <img src="docs/logos/github-actions.svg" width="32" alt="GitHub Actions"> | [GitHub Actions](https://github.com/features/actions) | Tests and deploys every push |
| <img src="docs/logos/trivy.png" width="32" alt="Trivy"> | [Trivy](https://trivy.dev) | Scans the repository for leaked secrets |

## Screenshots

### Server metrics in Grafana
I use the community dashboard Node Exporter Full.

![Grafana dashboard](docs/images/grafana.png)

### Alerts in Discord
![Discord alert](docs/images/discord-alert.png)

### Uptime Kuma
![Uptime Kuma monitors](docs/images/uptime-kuma.png)

### Deployment pipeline
![Successful pipeline run](docs/images/pipeline.png)

## How deployment works

1. I push a change from my Arch laptop
2. GitHub checks the Compose files and scans for secrets
3. If both pass the runner on the server copies the files and restarts what changed

Prometheus, Grafana and the rest of the monitoring stack are recreated on each deploy so config changes are picked up.

## Setup

1. Install Docker

   ```bash
   ansible-playbook -i ansible/inventory.ini ansible/install-docker.yml --ask-become-pass
   ```

2. Add a GitHub Actions runner on the server
3. Create these files on the server

   | File | Content |
   |------|------|
   | `~/traefik/.env` | `TRAEFIK_DASHBOARD_AUTH='user:hash'` |
   | `~/pihole/.env` | `PIHOLE_PASSWORD='yourpassword'` |
   | `~/monitoring/secrets/discord_webhook` | Your Discord webhook URL |

4. Push to `main`
5. Add the `.local` names to `/etc/hosts` on your own computer

The paths use my username `nusheen` so change them to yours.

## Limitations

* No HTTPS yet
* No automatic backups
* Dashboards are not saved in the repository
* The repository is public and uses a self hosted runner so outside pull requests need my approval

## Problems I solved

See the [troubleshooting log](docs/troubleshooting.md).
