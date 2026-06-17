# Minimal arm64 sidecar that wraps the official zurg-testing binary.
# zurg serves your Real-Debrid library as WebDAV (for Infuse, etc.) on :9999.
FROM debian:bookworm-slim

RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl unzip \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Pin the version; the binary is dynamically linked to glibc (hence debian, not alpine).
ARG ZURG_VERSION=v0.9.3-final
RUN curl -fSL "https://github.com/debridmediamanager/zurg-testing/releases/download/${ZURG_VERSION}/zurg-${ZURG_VERSION}-linux-arm64.zip" -o /tmp/zurg.zip \
 && unzip /tmp/zurg.zip -d /app \
 && rm /tmp/zurg.zip \
 && chmod +x /app/zurg

EXPOSE 9999
# zurg reads ./config.yml from its working dir (mounted via compose).
CMD ["/app/zurg"]
