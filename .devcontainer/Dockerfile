# Development image. The images used to run the tool are ../dockerfile and
# ../dockerfile-cpu.
FROM mcr.microsoft.com/devcontainers/python:3.13-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends ffmpeg \
    && rm -rf /var/lib/apt/lists/*

# Babashka static binary, for Intel/AMD and ARM (Apple Silicon) machines.
ARG BABASHKA_VERSION=1.13.232
RUN case "$(uname -m)" in \
        x86_64) arch=amd64 ;; \
        aarch64) arch=aarch64 ;; \
        *) echo "Unsupported architecture: $(uname -m)" >&2; exit 1 ;; \
    esac \
    && curl -fsSL -o /tmp/bb.tar.gz "https://github.com/babashka/babashka/releases/download/v${BABASHKA_VERSION}/babashka-${BABASHKA_VERSION}-linux-${arch}-static.tar.gz" \
    && tar -xzf /tmp/bb.tar.gz -C /usr/local/bin bb \
    && rm /tmp/bb.tar.gz

# CPU-only PyTorch first, so Whisper does not pull in the much larger GPU build.
RUN pip install --no-cache-dir torch --index-url https://download.pytorch.org/whl/cpu
RUN pip install --no-cache-dir openai-whisper==20250625

# alchemize.py expects these paths. They must be writable by the non-root user.
RUN mkdir -p /model-dir /app/tmp && chmod 777 /model-dir /app/tmp

# The Clojure code starts Whisper with "podman run ... whisper-cpu <options>".
# Whisper is already in this container, so this stand-in for podman drops
# everything up to "whisper-cpu" and runs the script with the options.
RUN printf '%s\n' \
    '#!/bin/sh' \
    'while [ $# -gt 0 ] && [ "$1" != whisper-cpu ]; do shift; done' \
    '[ $# -gt 0 ] || { echo "podman stand-in: only whisper-cpu is supported" >&2; exit 1; }' \
    'shift' \
    'exec python3 src/scripts/alchemize.py "$@"' \
    > /usr/local/bin/podman \
    && chmod +x /usr/local/bin/podman
