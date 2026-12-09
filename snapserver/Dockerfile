FROM debian:12-slim
LABEL Author="Rogger Fabri"

ENV DEBIAN_FRONTEND=noninteractive

# On a version bump: if the release includes snapcast/snapcast#1576, remove the keepalive
# workaround (see the ENV block below).
ARG snapcast_version=0.35.0
ARG target_arch=arm64
ARG dist=bookworm

RUN apt update && apt upgrade -y \
    ca-certificates \
    curl \
    dumb-init \
    libkeepalive0 \
    python3-minimal \
 && curl -sLO https://github.com/badaix/snapcast/releases/download/v${snapcast_version}/snapserver_${snapcast_version}-1_${target_arch}_${dist}.deb \
 && dpkg -i snapserver_${snapcast_version}-1_${target_arch}_${dist}.deb \
  ; apt update && apt -f install -y \
 && rm snapserver_${snapcast_version}-1_${target_arch}_${dist}.deb \
 && apt purge --auto-remove -y \
    gcc \
 && apt clean \
 && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* ~/.cache /root/.cache

RUN /usr/bin/snapserver -v

COPY meta_librespot.py /usr/share/snapserver/plug-ins/meta_librespot.py
RUN chmod +x /usr/share/snapserver/plug-ins/meta_librespot.py

EXPOSE 1704 1705 1780

# TCP keepalive on snapserver's sockets, so a client that vanished without closing its
# connection (power loss, Wi-Fi drop, reboot) is dropped after ~16 s instead of staying until
# something is written to it. Until then a reconnecting client with the same ID gets no stream
# changes: they go to the dead session (snapcast/snapcast#1575). Accepted sockets inherit
# SO_KEEPALIVE from the listening socket libkeepalive sets it on. The flip side: a client on an
# idle stream that is unreachable for ~16 s is dropped too, and reconnects by itself.
# A session with audio in flight is never probed; net.ipv4.tcp_retries2: 8 in the compose file
# covers that (mopidy-snapserver/docker-compose.yaml here, rpi4/mopidysnapserver in docker-stacks).
# Remove this ENV, libkeepalive0 above and both sysctls once a snapcast release includes
# snapcast/snapcast#1576.
ENV LD_PRELOAD=/usr/lib/libkeepalive.so \
    KEEPIDLE=10 \
    KEEPINTVL=2 \
    KEEPCNT=3

ENTRYPOINT ["dumb-init", "--"]
CMD ["snapserver"]

HEALTHCHECK --interval=60s --timeout=5s --retries=3 \
    CMD curl --connect-timeout 5 --silent --show-error --fail http://localhost:1780/ || exit 1
