# MultiQC

MultiQC combines analysis logs and results from multiple tools and samples into one interactive HTML report.

MultiQC is developed by the [MultiQC project](https://seqera.io/multiqc/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `multiqc` · `1.35-r2`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/multiqc/1.35-r2/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/multiqc) and [GHCR](https://github.com/taffish/multiqc/pkgs/container/multiqc).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

MultiQC 1.35 provides `multiqc` to combine existing tool logs into an interactive HTML report and a data directory. Flat plot export is included. The programs that generate the input logs are separate.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install multiqc 1.35-r2
```

## Quick Start

Run this in a writable directory containing logs or results from tools that MultiQC recognizes.

```sh
taf-multiqc-v1.35-r2 multiqc .
```

Open `multiqc_report.html` in a browser and inspect the extracted data in `multiqc_data/`.

## Usage

Show the TAFFISH wrapper help:

```sh
taf-multiqc --help
```

Show upstream MultiQC help and version:

```sh
taf-multiqc -- --help
taf-multiqc -- --version
taf-multiqc multiqc --help
taf-multiqc multiqc --version
```

Run MultiQC on the current directory:

```sh
taf-multiqc multiqc .
```

Run MultiQC on several output directories:

```sh
taf-multiqc multiqc raw_fastqc star_logs salmon_quant -o multiqc_out
```

Set a report filename, title, and JSON data output:

```sh
taf-multiqc multiqc . --filename sample_qc.html --title "Sample QC" --data-format json --force
```

Option-leading shorthand also works when the first argument is a MultiQC option:

```sh
taf-multiqc -o multiqc_out .
```

Because TAFFISH command mode treats a first non-option argument as an executable
inside the container, do not use `taf-multiqc .` as the common scan-current-
directory form. Use `taf-multiqc multiqc .` instead.

### Command Mode

This is a normal TAFFISH tool app with command mode enabled. The default wrapper
is intentionally thin:

```taf
<taf-app:container:ghcr.io/taffish/multiqc:1.35-r2>
multiqc ::*ARGV*::
```

That means you can also run helper commands inside the same container:

```sh
taf-multiqc python -c "import multiqc; print(multiqc.__version__)"
taf-multiqc python -c "import plotly, pyarrow, polars"
```

### TAFFISH help

```sh
taf-multiqc-v1.35-r2 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/multiqc/1.35-r2/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Outputs

By default, MultiQC writes:

- `multiqc_report.html`
- `multiqc_data/`

Use `--outdir`, `--filename`, `--force`, `--data-format`, `--module`,
`--exclude`, and `--config` to control ordinary MultiQC behavior. See upstream
MultiQC documentation for the complete CLI and configuration reference.

## Technical Details

Release: [v1.35-r2](https://github.com/taffish/multiqc/tree/v1.35-r2) · [Package manifest](https://github.com/taffish/multiqc/blob/ded4a842939b6a9074847820aa231bcc33ed8bc0/taffish.toml) · Image: `ghcr.io/taffish/multiqc:1.35-r2`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [MultiQC](https://github.com/MultiQC/MultiQC), a tool for
aggregating bioinformatics analysis results across many samples and tools into a
single interactive HTML report.

</details>

<details>
<summary>Package Identity</summary>

| Field | Value |
| --- | --- |
| name | `multiqc` |
| command | `taf-multiqc` |
| version | `1.35-r2` |
| kind | `tool` |
| container | `ghcr.io/taffish/multiqc:1.35-r2` |
| upstream | MultiQC `v1.35` |
| runtime version | Python package `multiqc==1.35` |

</details>

<details>
<summary>What This App Provides</summary>

This app installs upstream MultiQC 1.35 from PyPI in a Debian-based Python
runtime image. It includes the Python dependencies needed for normal HTML report
generation and data export, including Plotly, Kaleido, Polars, PyArrow, Pillow,
and YAML/config parsing libraries.

The container does not bundle upstream analysis tools such as FastQC, STAR,
Salmon, Samtools, aligners, or quantifiers. Run those tools separately, then
point MultiQC at their output directories.

</details>

<details>
<summary>Platform Notes</summary>

The image is intended for native `linux/amd64` and `linux/arm64` builds. It
uses Python 3.11 on Debian bookworm and installs `multiqc==1.35` from PyPI.

Kaleido runtime libraries and fonts are included so flat Plotly image export can
work in the container. MultiQC 1.35 pins `kaleido==0.2.1`, so Plotly may print a
Kaleido deprecation warning during image export even though the smoke PNG export
passes. PDF or LaTeX-heavy report export paths are not the main smoke-covered
workflow for this app.

</details>

<details>
<summary>Smoke Coverage</summary>

The app smoke metadata checks:

- the `multiqc`, `python`, and `python3` commands exist;
- the installed Python package version is exactly `1.35`;
- upstream `multiqc --version` and `multiqc --help` run;
- core Python dependencies import successfully;
- a minimal custom-content report is generated with HTML and JSON data output;
- Plotly/Kaleido can write a small PNG image.

These checks validate container packaging and basic report generation. They do
not replace full scientific validation of every MultiQC parser module.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0-or-later.

### Upstream

- Source: <https://github.com/MultiQC/MultiQC>
- Documentation: <https://docs.seqera.io/multiqc>
- Website: <https://seqera.io/multiqc/>
- License: GPL-3.0-or-later
- Citation: Ewels et al. 2016, doi: `10.1093/bioinformatics/btw354`, PMID:
  `27312411`

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
