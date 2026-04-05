# ai-skills

A collection of AI skills for personal and project use.

## Installation

```bash
npx skills add woofdogtw/ai-skills
```

Or from a local path:

```bash
npx skills add ./skills/sylvia-iot-services --global
```

## Skills

### [sylvia-iot-services](skills/sylvia-iot-services/)

Deploy, manage, and operate [Sylvia-IoT](https://github.com/woofdogtw/sylvia-iot-core) platform services.

Supports four deployment methods:

| Method | Use Case |
|--------|----------|
| scripts | Local dev/test with native binaries |
| compose | Docker Compose (NAS, Portainer) |
| kustomize | Kubernetes |
| systemd | Ubuntu/Debian production |

## License

MIT
