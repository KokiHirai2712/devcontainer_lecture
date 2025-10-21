FROM debian:bookworm-slim

RUN apt-get update && apt update && apt-get install -y \
    curl \
    tmux \
    && rm -rf /var/lib/apt/lists/*

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/