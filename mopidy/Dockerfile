# syntax=docker/dockerfile:1
FROM debian:13-slim
LABEL Author="Rogger Fabri"

ARG ARCH=amd64
ARG GST_PLUGIN_SPOTIFY_VERSION_PATH=0.15.0-alpha.1-4
ARG GST_PLUGIN_SPOTIFY_VERSION_FILE=0.15.0.alpha.1-4

ENV DEBIAN_FRONTEND=noninteractive

# python3-pip goes in without its Recommends (build-essential, python3-dev): every
# extension below ships a pure-Python wheel, and the compiler toolchain only added
# libc6-dev/linux-libc-dev, the bulk of the image's CVEs.
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt update \
 && apt upgrade -y \
 && apt install -y \
    ca-certificates \
    curl \
    dumb-init \
    libshout3 \
    mopidy \
    patch \
    sudo \
 && apt install -y --no-install-recommends python3-pip

# Debian's python3-* packages (typing_extensions, idna, ...) have no RECORD file,
# so pip cannot upgrade them for the Mopidy extensions: install pip's copies over them.
RUN --mount=type=cache,target=/root/.cache/pip \
    mkdir -p ~/.config/pip \
 && printf "[global]\nbreak-system-packages = true\n" | tee ~/.config/pip/pip.conf \
 && pip install --ignore-installed \
    "Mopidy==3.4.2" \
    Mopidy-Iris \
    Mopidy-Local \
    Mopidy-Mobile \
    Mopidy-MPD \
    Mopidy-Spotify==5.0.0a3 \
    Mopidy-TuneIn

# Mopidy 3.4.2 + Debian 13's GStreamer 1.26.2: every http stream lookup (radio, TuneIn)
# fails with "'StructureWrapper' object has no attribute 'get_name'" and queues nothing.
# Backport of upstream's fix (mopidy#2205, Mopidy 4.x only). Mopidy stays on 3.x because
# Mopidy-Iris has no release that loads on Mopidy 4 (jaedb/Iris#999); drop this patch and
# the 3.4.2 pin together when moving to 4. patch fails the build if it no longer applies.
COPY patches/mopidy-3.4.2-gst-1.26-structure-name.patch /tmp/
RUN patch -d /usr/local/lib/python3.13/dist-packages -p1 < /tmp/mopidy-3.4.2-gst-1.26-structure-name.patch \
 && rm /tmp/mopidy-3.4.2-gst-1.26-structure-name.patch

RUN curl -L -o gst-plugin-spotify_${GST_PLUGIN_SPOTIFY_VERSION_FILE}_${ARCH}.deb https://github.com/kingosticks/gst-plugins-rs-build/releases/download/gst-plugin-spotify_${GST_PLUGIN_SPOTIFY_VERSION_PATH}/gst-plugin-spotify_${GST_PLUGIN_SPOTIFY_VERSION_FILE}_${ARCH}.deb \
 && dpkg -i gst-plugin-spotify_${GST_PLUGIN_SPOTIFY_VERSION_FILE}_${ARCH}.deb \
  ; apt update && apt -f install -y \
 && rm gst-plugin-spotify_${GST_PLUGIN_SPOTIFY_VERSION_FILE}_${ARCH}.deb

RUN sh -c 'echo "mopidy ALL=NOPASSWD: /usr/local/lib/python3.13/dist-packages/mopidy_iris/system.sh" >> /etc/sudoers'

USER mopidy

EXPOSE 6600
EXPOSE 6680
EXPOSE 5555/udp

COPY ./start.sh /start.sh

ENTRYPOINT ["dumb-init", "--"]
CMD ["/start.sh"]

HEALTHCHECK --interval=60s --timeout=5s --retries=3 \
    CMD curl --connect-timeout 5 --silent --show-error --fail http://localhost:6680/ || exit 1
