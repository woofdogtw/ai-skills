---
name: sylvia-iot-services
description: Deploy, manage, and operate Sylvia-IoT platform services. Use this skill whenever the user wants to start, stop, reset, or check the status of Sylvia-IoT services — whether for local development, E2E testing, demos, or production. Triggers on mentions of sylvia-iot-core, sylvia-router, or any Sylvia-IoT deployment context, even if the user doesn't say "deploy" explicitly (e.g. "I need the backend up for testing", "set up a demo environment", "switch from core to router").
---

# Sylvia-IoT Services

Sylvia-IoT is an open-source IoT platform that routes device messages to applications.
Core modules: auth, broker, coremgr, data. The `sylvia-router` binary bundles all core modules plus IP router functionality.

All deployment logic lives in the [woofdogtw/sylvia-iot-deployment](https://github.com/woofdogtw/sylvia-iot-deployment) repo.
**Always download the latest scripts from GitHub to `/tmp/sylvia-iot-deployment/` before running anything** — these scripts are the source of truth and handle all the complexity.

## Step 1: Download Scripts

```bash
if [ -d /tmp/sylvia-iot-deployment ]; then
  git -C /tmp/sylvia-iot-deployment pull
else
  git clone https://github.com/woofdogtw/sylvia-iot-deployment /tmp/sylvia-iot-deployment
fi
```

## Step 2: Clarify Intent

Ask what's needed. Use context clues to skip obvious questions. When in doubt, apply the defaults below.

| Question | Options | Default |
|----------|---------|---------|
| Operation | start / stop / status / reset-db / remove | start |
| Deployment method | scripts / compose / kustomize / systemd | scripts |
| Binary | core / router | **router** |
| Optional services | lora-ifroglab, app-demo | both (demo), none (E2E test) |
| GUI | yes / no | yes (demo), no (E2E test) |
| Database (scripts only) | sqlite / mongodb | sqlite |
| Message queues (scripts only) | amqp / mqtt / rumqttd | amqp; rumqttd without Docker |

**Tip:** If the user mentions "testing" or "E2E", lean toward `--bin core` or `--bin router` without GUI. If they mention "demo" or "show", use router + lora-ifroglab + app-demo + GUI.

`--mq` selects the message queues:
- `amqp`: RabbitMQ + EMQX in Docker; everything uses AMQP.
- `mqtt`: EMQX only in Docker; everything uses MQTT.
- `rumqttd`: the rumqttd built in sylvia-iot-core/router, no Docker with sqlite (for example on a Raspberry Pi). Demo and test only: no MQ accounts or ACLs, MQTT 5 on port 1883 only, no MQTTS.

The demo network and application keep the MQ of the first start, so run `./reset-db.sh` after changing `--mq`.

**Common combo for demos:**
```bash
./start.sh --bin router --with lora-ifroglab,app-demo --gui
./start.sh --mq rumqttd --bin router --with lora-ifroglab,app-demo --gui   # without Docker
```

For `--bin router` on a real device, set the `ifname` of `router.wan` and `router.lan` in `config.json5` to its interfaces, and leave out `wlan`/`wwan` unless asked. Never point them at the interface of the current SSH connection: router APIs that change network settings act on these interfaces.

## Step 3: Check Prerequisites

Before running scripts, verify:
- **Docker**: `docker info` (all methods except systemd for infra, and scripts with `--mq rumqttd` and sqlite)
- **sqlite3**: `command -v sqlite3` (scripts method with sqlite)
- **openssl**: `command -v openssl` (scripts and systemd methods, for the PKCE login of platform initialization)
- **kubectl + kustomize**: `kubectl version` (kustomize method)
- **sudo access**: systemd method requires `sudo`

If something is missing, tell the user what to install and stop.

## Step 4: Run the Appropriate Scripts

### scripts/ — Local dev/test (native binaries)

```bash
cd /tmp/sylvia-iot-deployment/scripts

# Start
./start.sh [--db sqlite|mongodb] [--bin core|router] [--mq amqp|mqtt|rumqttd] [--with lora-ifroglab,app-demo] [--gui] [--host HOSTNAME]

# Stop (containers stopped but not removed)
./stop.sh

# Status
./status.sh

# Reset database only
./reset-db.sh [--db sqlite|mongodb]
```

No "remove" operation for scripts — just stop. Data persists in the scripts/ directory.

### compose/ — Docker Compose

```bash
cd /tmp/sylvia-iot-deployment/compose

# Start (also configures .env)
./setup.sh [--with lora-ifroglab,app-demo] [--host HOSTNAME] [--port PORT]

# Stop (containers removed, data volumes kept)
./setup.sh --down

# Remove everything including data
./setup.sh --down-v
```

### kustomize/ — Kubernetes

```bash
cd /tmp/sylvia-iot-deployment/kustomize/overlays/sylvia-iot-core

# Start
./install.sh

# Remove
kubectl delete -k .
```

Note: `sylvia-router` is NOT supported in kustomize (it manages host network interfaces).

### systemd/ — Ubuntu/Debian production

```bash
cd /tmp/sylvia-iot-deployment/systemd

# Install and start
sudo ./install.sh [--bin core|router] [--with lora-ifroglab,app-demo] [--gui] [--host HOSTNAME]

# Uninstall
sudo ./install.sh --uninstall
```

## Default Credentials

| Service | URL | Credentials |
|---------|-----|-------------|
| Sylvia-IoT + GUI | http://localhost:1080, https://localhost:1443 | admin / admin |
| RabbitMQ | http://localhost:15672 (only with `--mq amqp`) | guest / guest |
| EMQX Dashboard | http://localhost:18083 (not with `--mq rumqttd`) | admin / public |

HTTPS uses a demo CA: `certificates/sylvia-iot-ca.crt` in `scripts/`, `systemd/` and `kustomize/overlays/sylvia-iot-core/`; compose generates its own CA in the certificate volume. Trust it or use `curl --cacert`.

The seeded OAuth2 clients `public` and `sylvia-iot-gui` have no secret. Since Sylvia-IoT 0.6 there is no seeded private client: for client_credentials (SDKs, MCP server), create a private client with a user that has the needed roles. Its secret is shown only once, when it is created or regenerated.

## Switching Between core and router

Both `sylvia-iot-core` and `sylvia-router` listen on ports 1080 (HTTP) and 1443 (HTTPS). To switch:
1. Stop the currently running service
2. Start the new one

For scripts method, `start.sh` stops the other binary before starting, so one command is enough:
```bash
./start.sh --bin router   # or --bin core
```

`start.sh` stops with an error when port 1080 or a container port is used by another program. Tell the user which port is busy instead of retrying.
