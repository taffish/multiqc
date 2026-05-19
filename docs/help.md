taf-multiqc 1.35-r1

TAFFISH wrapper for MultiQC, a report generator that aggregates recognised
bioinformatics analysis logs and custom content across many samples into one
interactive HTML report.

Usage:
  taf-multiqc [TAF-APP-OPTION]
  taf-multiqc multiqc [MULTIQC-ARGS...]
  taf-multiqc [MULTIQC-OPTION] [MULTIQC-ARGS...]
  taf-multiqc [IN-CONTAINER-COMMAND] [ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Help and version:
  taf-multiqc -- --help
  taf-multiqc -- --version
  taf-multiqc multiqc --help
  taf-multiqc multiqc --version

Recommended examples:
  taf-multiqc multiqc .
  taf-multiqc multiqc raw_fastqc star_logs salmon_quant -o multiqc_out
  taf-multiqc multiqc . --filename sample_qc.html --title "Sample QC"
  taf-multiqc multiqc . --data-format json --force
  taf-multiqc -o multiqc_out .
  taf-multiqc python -c "import multiqc; print(multiqc.__version__)"

Common MultiQC options:
  -o, --outdir        Output directory
  -n, --filename      Output report filename
  -f, --force         Overwrite existing reports
  -c, --config        YAML config file
  -m, --module        Run only selected modules
  -e, --exclude       Exclude selected modules
  --data-format       Format for parsed data output, such as tsv, json, yaml
  --title             Report title
  --comment           Report comment
  --export            Export flat plot images when supported by the template
  --strict            Treat parsing warnings more strictly

Command-mode note:
  MultiQC commonly takes an input directory as a positional argument, such as
  ".". Because TAFFISH command mode treats a first non-option argument as an
  executable inside the container, the clearest form is:

    taf-multiqc multiqc .

  The option-leading shorthand also works when the first argument is a MultiQC
  option:

    taf-multiqc -o multiqc_out .

  Do not use "taf-multiqc ." as the common directory-scan form.

Notes:
  - MultiQC scans input directories for recognised tool logs and writes
    multiqc_report.html plus a multiqc_data/ directory by default.
  - This image installs upstream MultiQC 1.35 from PyPI with its Python
    dependencies, including Plotly, Kaleido, Polars, PyArrow, and Pillow.
  - Kaleido runtime libraries and fonts are included for flat plot export.
    MultiQC 1.35 pins kaleido==0.2.1, so Plotly may print a deprecation warning
    while PNG export still works in the smoke test.
  - This image does not bundle upstream analysis tools such as FastQC, STAR,
    Salmon, Samtools, or aligners; it reads their existing output logs.
  - PDF or LaTeX-heavy report export paths are not the primary smoke-covered
    workflow for this app.

Container:
  image: ghcr.io/taffish/multiqc:1.35-r1
  platforms: linux/amd64, linux/arm64

Upstream:
  source: https://github.com/MultiQC/MultiQC
  docs:   https://docs.seqera.io/multiqc
  site:   https://seqera.io/multiqc/
  license: GPL-3.0-or-later
