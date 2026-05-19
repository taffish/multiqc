ARG MULTIQC_VERSION=1.35

FROM python:3.11-slim-bookworm

ARG MULTIQC_VERSION
ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONNOUSERSITE=1
ENV PIP_NO_CACHE_DIR=1
ENV MPLBACKEND=Agg

RUN set -eux; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            fontconfig \
            fonts-dejavu-core \
            libasound2 \
            libatk-bridge2.0-0 \
            libatk1.0-0 \
            libcups2 \
            libdbus-1-3 \
            libdrm2 \
            libgbm1 \
            libglib2.0-0 \
            libgtk-3-0 \
            libnss3 \
            libx11-6 \
            libx11-xcb1 \
            libxcb1 \
            libxcomposite1 \
            libxdamage1 \
            libxext6 \
            libxfixes3 \
            libxrandr2 \
            libxrender1 \
            libxshmfence1 \
            libxss1 \
            libxtst6; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    python -m pip install --no-cache-dir --only-binary=:all: "multiqc==${MULTIQC_VERSION}"

RUN set -eux; \
    command -v multiqc >/dev/null; \
    test "$(python -c 'import importlib.metadata; print(importlib.metadata.version("multiqc"))')" = "${MULTIQC_VERSION}"; \
    test "$(python -c 'import importlib.metadata; print(importlib.metadata.version("kaleido"))')" = "0.2.1"; \
    multiqc --version 2>&1 | grep -F "${MULTIQC_VERSION}" >/dev/null; \
    multiqc --help 2>&1 | grep -F "Usage:" >/dev/null; \
    python -c "import multiqc, plotly, pyarrow, polars, yaml, rich_click, pydantic, kaleido"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=multiqc
