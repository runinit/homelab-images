# homelab-images

Custom container images for the HomeLab Swarm cluster, built by GitHub Actions and published to GHCR (`ghcr.io/runinit/*`).

## Images

| Image | Tag | Purpose |
| --- | --- | --- |
| `ghcr.io/runinit/agentgateway-open-design-ssh` | `1.7.0` | Upstream `cr.agentgateway.dev/agentgateway:v1.7.0` packaged on `debian:trixie-slim` with `openssh-client` + `ca-certificates` for SSH-tunneled `open-design` MCP access. |
