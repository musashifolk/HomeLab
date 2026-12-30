# Troubleshooting log

## Discord webhook was public
I had written it directly into `alertmanager.yml`. I replaced the webhook and moved it into a file that Git ignores. This needed a newer Alertmanager. Deleting a secret from a file does not remove it from Git history.

## Alerts failed with "invalid control character in URL"
Pasting the webhook had added hidden characters to the file. I found the error with `docker logs alertmanager` and rewrote the file with only the URL.

## Traefik could not see any containers
My Traefik version used an old Docker API that my Docker no longer accepted. Upgrading to v3.8.3 fixed it.

## HostDown alert after the server IP changed
The IP was written into the Prometheus config. I changed it to `host.docker.internal`.

## Pipeline was green but nothing changed
I had deleted the file sync step while editing the workflow. The old file dates on the server showed it. I restored the step and put each command on its own line so failures stop the job.

## Uptime Kuma showed everything down
The monitors used container IPs which change when containers are recreated. I switched them to container names.

## Old software
I replaced Promtail with Alloy because Promtail reached end of life. I removed Watchtower because it is archived.
