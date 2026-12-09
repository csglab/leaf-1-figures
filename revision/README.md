# LEAF-1 revision figures

Notebooks and staged tables that regenerate the figures that are new or
revised in the revised manuscript and its Supplementary Information. Same layout
and conventions as the `leaf-1-figures` repository, so these can be merged into
it.

Each notebook reads only the tables in the `data/` directory next to it and
writes only to the adjacent `output/`. Nothing here needs the analysis data
(`../data/`, 3.5 GB), the upstream H5 files, or any path outside `figure/`.

## Organization

```
figure/
├── cfdna/
│   ├── notebook/   one notebook per figure group (see map below)
│   ├── data/       input tables read by the notebooks
│   └── output/     generated figures (.pdf, .png, .svg) and source-data .tsv
├── scatac/
│   ├── notebook/
│   ├── data/
│   └── output/
├── tcga/
│   ├── notebook/
│   ├── data/
│   └── output/
├── src/leaf1figures/        shared matplotlib style (set_paper_style, savefig, OKABE_ITO)
├── make_manifests.py        recompute the two checksum manifests
├── NOTEBOOK_PROVENANCE.tsv  figure number, notebook, output, source script + command, input tables
├── DATA_MANIFEST.tsv        size and SHA-256 for each input table
├── FIGURE_OUTPUTS.tsv       size and SHA-256 for each output
└── environment.yml
```

## Figure map

Figure numbers are those of the revised manuscript and Supplementary
Information. Each output is written as `<stem>.pdf`, `.png`, `.svg` and a
source-data `<stem>.tsv` in `<modality>/output/`; its notebook is
`<modality>/notebook/<notebook>.ipynb`, where the modality is the stem's prefix
(`cfdna`, `scatac` or `tcga`).

| Figure | Output | Notebook |
|---|---|---|
| Fig. 2g | `scatac_gse129785_umap_panel_by_celltype_main` | `scatac_gse129785_validation` |
| Fig. 2h | `scatac_gse129785_scib_summary_main` | `scatac_gse129785_validation` |
| Fig. 4b | `cfdna_binning_taskspecific_main` | `cfdna_taskspecific_benchmark` |
| Fig. 4d | `cfdna_external_lm_model_size` | `cfdna_dnalm_baselines` |
| Fig. 5d | `cfdna_fragment_subsampling_seeds` | `cfdna_fragment_subsampling_seeds` |
| Fig. 5h; Supp. Table 5 | `cfdna_nocristiano_auc_bars` | `cfdna_nocristiano_paired` |
| Fig. 5i; Supp. Table 5 | `cfdna_nocristiano_delta_forest` | `cfdna_nocristiano_paired` |
| Fig. 5j | `cfdna_loco_nocristiano_specific_vs_loco` | `cfdna_loco_nocristiano` |
| Fig. 6b | `cfdna_kidney_fig6a_ichorcna` | `cfdna_kidney_fig6` |
| Fig. 6c | `cfdna_kidney_fig6b_roc` | `cfdna_kidney_fig6` |
| Fig. 6d | `cfdna_kidney_fig6c_pr` | `cfdna_kidney_fig6` |
| Fig. 6e | `cfdna_kidney_fig6d_length_matching` | `cfdna_kidney_fig6` |
| Extended Data Fig. 1a | `scatac_grouped_cv_auc` | `scatac_atlas_grouped_cv` |
| Extended Data Fig. 1b | `scatac_dnalm_grouped_cv_mean_auc` | `scatac_dnalm_baselines` |
| Extended Data Fig. 1c | `scatac_dnalm_grouped_cv_delta_auc` | `scatac_dnalm_baselines` |
| Extended Data Fig. 1d | `scatac_atlas_fulldepth_umap_panel_by_category_supp` | `scatac_atlas_representation_comparison` |
| Extended Data Fig. 1e | `scatac_atlas_fulldepth_scib_summary_supp` | `scatac_atlas_representation_comparison` |
| Extended Data Fig. 1f | `scatac_ccre_fragment_ablation` | `scatac_ccre_fragment_ablation` |
| Extended Data Fig. 2a-c | `cfdna_pretraining_ablations` | `cfdna_pretraining_ablations` |
| Extended Data Fig. 2d | `cfdna_epithelial_marker_percentiles` | `cfdna_epithelial_contribution` |
| Extended Data Fig. 2e | `cfdna_epithelial_celltype_ora` | `cfdna_epithelial_contribution` |
| Extended Data Fig. 3 | `cfdna_kidney_fragment_length_and_length_ablation` | `cfdna_kidney_fragment_length_and_length_ablation` |
| Supp. Fig. 4 | `scatac_embedding_vs_binning_hybrid_combined` | `supp_scatac_embedding_vs_binning_resolution` |
| Supp. Fig. 5 | `scatac_atlas_umap_scib_combined_supp` | `scatac_atlas_representation_comparison` |
| Supp. Fig. 6 | `scatac_motif_fire_vs_homer` | `scatac_motif_fire_vs_homer` |
| Supp. Fig. 8 | `cfdna_kmer_lm_delta_auc` | `cfdna_dnalm_baselines` |
| Supp. Fig. 10 | `cfdna_mil_vs_lr_delta` | `cfdna_mil_vs_lr` |
| Supp. Fig. 15 | `cfdna_hybrid_emb_bin_auc` | `cfdna_hybrid_emb_bin` |
| Supp. Fig. 16 | `cfdna_subsampling_seeds_vs_healthy` | `cfdna_fragment_subsampling_seeds` |
| Supp. Fig. 17 | `cfdna_subsampling_seeds_vs_other` | `cfdna_fragment_subsampling_seeds` |
| Supp. Fig. 18 | `cfdna_subsampling_variability` | `cfdna_fragment_subsampling_seeds` |
| Supp. Fig. 19 | `cfdna_ctdna_bin_auc_breast` | `cfdna_ctdna_bin_auc` |
| Supp. Fig. 21 | `cfdna_kidney_coordinate_baselines_depth` | `cfdna_kidney_coordinate_baselines` |
| Supp. Fig. 22 | `cfdna_kidney_zeroshot_auc_extended` | `cfdna_kidney_zeroshot` |
| Supp. Fig. 23 | `tcga_layer_sweep_auc` | `tcga_layer_sweep` |
| Supp. Fig. 24 | `scatac_leaf1_vs_snapatac_auc_ntissues` | `scatac_leaf1_vs_snapatac_auc` |
| Supp. Table 2 | `cfdna_fragment_efficiency_seeds_ci.tsv` | `cfdna_fragment_subsampling_seeds` |
| Supp. Table 5 | `cfdna_nocristiano_auc_bars.tsv` (AUCs, 95% CIs), `cfdna_nocristiano_delta_forest.tsv` (sample counts, ΔAUC) | `cfdna_nocristiano_paired` |

Also written, not in the manuscript: `cfdna_fragment_efficiency_seeds` (the
4-seed version of Fig. 5e; the manuscript keeps the seed-42 panel) and the
per-task subsampling tables `cfdna_subsampling_seeds_table.tsv` and
`cfdna_subsampling_seeds_gains_all_baselines.tsv`.

Outputs were renamed on the way in: two of the original files had the same name
and would have collided in a flat `output/`. `NOTEBOOK_PROVENANCE.tsv` records
where each figure comes from.

## Running

```bash
conda env create -f environment.yml
conda activate leaf1-paper-repro
```

Open a notebook and run it top to bottom. The first cell resolves `data/`,
`output/` and `src/` itself, so a notebook runs from its own directory or from
its modality directory. To regenerate everything:

```bash
cd figure && jupyter nbconvert --to notebook --execute --inplace */notebook/*.ipynb
```

## Where the numbers come from

Each staged table is the **cut point** for its figure: the smallest table that
still holds every number the panel draws. Everything upstream of it -- UMAP
fitting, the scIB panel, SnapATAC, grouped CV, the MIL/LR sweeps, the
contribution and ORA analyses -- stays in `../src/` and is *not* re-run here.
Most of it needs cluster storage that is not mounted everywhere, which is
exactly why the cut point exists.

`../stage_data.py` (in the analysis directory, not in this repo) is the
bridge. It reads `../output/`, `../data/` and the upstream cell metadata, and
writes `*/data/`. Running it is not required to reproduce the figures; it
exists so every staged table has a recorded origin and so a re-run of an
upstream analysis can be pushed through in one command.

Two details there are load-bearing rather than cosmetic:

* Staged floats are written at `%.17g` and read back with
  `float_precision="round_trip"`. pandas' defaults lose the last significant
  digit on both sides, which is enough to move an autoscaled axis limit onto a
  different tick and shift a whole panel by a pixel.
* UMAP coordinates are copied at full precision. Rounding them to 4 decimals
  moves about 0.1% of the rendered pixels.

## Reproduction status

A clean re-run reproduces every PNG and every source-data TSV byte for byte.
PDF and SVG checksums in `FIGURE_OUTPUTS.tsv` change on every run (matplotlib
writes a creation timestamp and random SVG element IDs) although the rendered
figure is identical. Re-run `make_manifests.py` after regenerating.

Fonts: Arial first, then DejaVu Sans, Helvetica and Liberation Sans. Where Arial
is not installed, PNG and PDF are rendered in DejaVu Sans; SVG keeps text as
text, so it opens in Arial on a machine that has it.
