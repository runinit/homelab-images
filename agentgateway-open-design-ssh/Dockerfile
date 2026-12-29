FROM cr.agentgateway.dev/agentgateway:v1.7.0 AS gateway

FROM debian:trixie-slim
LABEL org.opencontainers.image.source="https://github.com/runinit/homelab-images"
LABEL org.opencontainers.image.description="AgentGateway v1.7.0 with OpenSSH client for open-design MCP"
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates openssh-client \
    && rm -rf /var/lib/apt/lists/* \
    && useradd --uid 1000 --user-group --no-create-home --shell /usr/sbin/nologin agentgateway
COPY --from=gateway /app/agentgateway /app/agentgateway
ENV AGENTGATEWAY_ENV=container
USER 1000:1000
ENTRYPOINT ["/app/agentgateway"]
