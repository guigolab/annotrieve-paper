# Annotrieve paper

Data, analyses and figures for the [Annotrieve](https://genome.crg.es/annotrieve) paper.

## Layout

| Path | Content |
|---|---|
| `build_datafreeze.py` | Downloads the Annotrieve catalogue and the NCBI GenBank assembly list into a datafreeze |
| `datafreeze_261210/` | The frozen data used in the paper; `manifest.json` records sources, dates and checksums |
| `analyses/busco/` | Lineage-specific BUSCO runs (SLURM); the final result is `busco_lineage_specific.tsv` |
| `figures/src/` | One script per figure or table, plus shared helpers (`utils.py`, `webshot.py`) |
| `figures/pdf/`, `figures/png/`, `figures/tables/` | Generated figures and tables, named after their script's number |
| `figures/misc/` | Notes on the annotations shown in figure 3 |

Each Python script starts with a docstring describing its inputs, method, outputs and usage.

## Regenerate a figure

```bash
conda env create -f environment.yml
conda activate annotrieve_figures
python figures/src/01_annotation_coverage.py
```

Figures use only files in this repository, except `03_entrypoint.py`, which captures the live website and
also needs Inkscape and Chromium (`playwright install chromium`).

The BUSCO analysis has its own environment, `analyses/busco/environment.yml`. Its steps are
`build_commands.py`, `submit.sh` (proteins, then BUSCO) and `combine_results.py`.
