# Installation options

1. Install with conda:

```bash
conda install -c conda-forge -c bioconda coidb
```

2. Download a release from the '**Releases**' section, unpack it and install:

```bash
python -m pip install .
```

3. Clone git repository and build

```bash
git clone https://github.com/johnne/coidb.git
python -m pip install .
```

### Dependencies

This tool depends on software defined in the `environment.yml` file. 

If you install the package with conda this also installs all requirements at the
same time. If you instead install a release or clone the repo, please make sure 
that the required software is available in your `PATH`.
