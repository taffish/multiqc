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
    multiqc --version 2>&1 | grep -F "${MULTIQC_VERSION}" >/dev/null; \
    multiqc --help 2>&1 | grep -F "Usage:" >/dev/null; \
    python -c "import multiqc, plotly, pyarrow, polars, yaml, rich_click, pydantic"

RUN set -eux; \
    mkdir -p /tmp/taf-multiqc-custom; \
    cd /tmp/taf-multiqc-custom; \
    printf 'id: "taf_custom_metrics"\nsection_name: "TAFFISH Custom Metrics"\ndescription: "Minimal custom content smoke test."\nplot_type: "bargraph"\npconfig:\n  id: "taf_custom_bargraph"\n  title: "TAFFISH Custom Metrics"\n  ylab: "Count"\ndata:\n  sample_a:\n    metric_a: 12\n    metric_b: 4\n  sample_b:\n    metric_a: 8\n    metric_b: 9\n' > metrics_mqc.yaml; \
    multiqc . --outdir out --data-format json --force --quiet; \
    test -s out/multiqc_report.html; \
    test -s out/multiqc_data/multiqc_data.json; \
    grep -F "TAFFISH Custom Metrics" out/multiqc_report.html >/dev/null; \
    grep -F "taf_custom_bargraph" out/multiqc_data/multiqc_data.json >/dev/null; \
    python -c 'import os, plotly.graph_objects as go; fig = go.Figure(data=[go.Bar(x=["sample"], y=[1])]); fig.write_image("/tmp/taf-multiqc-kaleido.png"); assert os.path.getsize("/tmp/taf-multiqc-kaleido.png") > 0'; \
    cd /; \
    rm -rf /tmp/taf-multiqc-custom /tmp/taf-multiqc-kaleido.png

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=multiqc
