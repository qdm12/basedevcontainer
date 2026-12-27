# syntax=docker/dockerfile:1

# GitHub Codespaces builds this image inside the codespace's virtual machine, from the published
# Debian image. It is the extension point: add apt packages, CLIs, or your own FROM here.
# Prefer this Dockerfile over a postCreateCommand for anything installed. A prebuilt codespace caches
# the built image, so build-time work is paid once for everyone who opens the repository.
# Debian rather than Alpine, unlike the image this repository ships by default: the dev container
# features - Docker-in-Docker first among them - are Debian-only, and Codespaces' own tooling assumes a
# Debian-ish base.
FROM ghcr.io/qdm12/basedevcontainer:debian

# The Docker-in-Docker feature enabled in devcontainer.json next to this file needs sudo: its
# entrypoint starts dockerd with `sudo /bin/sh -c ...` as the non-root user, and it installs no
# sudoers rule of its own.
USER root
RUN set -eux \
    && apt-get update \
    && apt-get install -y --no-install-recommends sudo \
    && rm -rf /var/lib/apt/lists/* \
    && printf '#1000 ALL=(root) NOPASSWD: ALL\n' > /etc/sudoers.d/devcontainer \
    && chmod 0440 /etc/sudoers.d/devcontainer \
    && visudo -c
USER user
