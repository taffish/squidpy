squidpy 1.8.5-r1

Quick start:
  taf-squidpy python analysis.py
  taf-squidpy python "'scripts/spatial analysis.py'"
  taf-squidpy python -c '"import squidpy as sq; print(sq.__version__)"'
  taf-squidpy -- --help
  Python 3.13 runs your code. Quote each word with spaces twice as above.
  Use scripts for multiline code. Keep site initialization on for Squidpy.
  Wrapper history can record arguments. Keep credentials out of command lines.

Try a synthetic example in a new output directory:
  taf-squidpy python /opt/squidpy/share/testdata/squidpy_smoke.py graph example
  Check example/squidpy_graph.h5ad, moran.tsv and aligned.tsv. Other modes:
  ligrec writes local interaction tables, image writes a TIFF, PNG and Zarr
  store, and features writes features.h5ad plus grayscale TIFF checks.
  The two-region graph PNG has overlapping colorbar labels. Read the values
  in adata.uns["region_nhood_enrichment"]["zscore"]. Redraw in your script:
  sq.pl.nhood_enrichment(adata, cluster_key="region", figsize=(5, 4))
  plt.savefig("new-graph.png", bbox_inches="tight")
  A higher DPI alone leaves the scale crowded. Use a new file.
  Change the directory for each run. A failed run can leave partial results.

Inputs and outputs:
  Read local H5AD, TIFF or SpatialData/Zarr files from your working directory.
  Graph methods usually need adata.obsm["spatial"]; image feature extraction
  needs aligned images and labels. Your script chooses output paths for H5AD,
  Zarr, tables or plots; allow writable scratch space for large images.
  Scripts may overwrite existing files. Choose new paths and inspect outputs.
  sq.experimental.tl.align_landmarks fits paired coordinates. CPU STalign
  uses JAX. Check the scale of per-cell intensity features when upgrading.
  This image retains the centrosome grayscale adapter for Pillow 13.
  Save PNG/SVG/PDF via Matplotlib. To explore SpatialData interactively,
  use the separate taf-spatialdata spatialdata-gui command.

Examples and interaction tables:
  Working with project files does not require a dataset library.
  taf-squidpy squidpy-data catalog
  taf-squidpy squidpy-data install --dataset visium_fluo_adata_crop --dry-run
  Choose individual datasets. Preview size, source, rights and destination;
  allow for the private download cache, installed copy and free-space reserve.

Prepare once (run one backend command):
  LIB="$HOME/.local/share/taffish/datasets/squidpy"
  mkdir -p "$LIB" && chmod 0755 "$LIB"
  export TAFFISH_SQUIDPY_DATASET_AUTO_MOUNT=0
  TAFFISH_CONTAINER_BACKEND=docker TAFFISH_DOCKER_RUN_ARGS="--user $(id -u):$(id -g) -v '$LIB:/dataset-install:rw'" taf-squidpy squidpy-data install --dataset visium_fluo_adata_crop --fetch
  TAFFISH_CONTAINER_BACKEND=podman TAFFISH_PODMAN_RUN_ARGS="--userns keep-id --user $(id -u):$(id -g) -v '$LIB:/dataset-install:rw'" taf-squidpy squidpy-data install --dataset visium_fluo_adata_crop --fetch
  TAFFISH_CONTAINER_BACKEND=apptainer TAFFISH_APPTAINER_RUN_ARGS="--bind '$LIB:/dataset-install:rw'" taf-squidpy squidpy-data install --dataset visium_fluo_adata_crop --fetch
  unset TAFFISH_SQUIDPY_DATASET_AUTO_MOUNT
  Use a dedicated directory you own. An administrator can instead prepare
  /usr/local/share/taffish/datasets/squidpy once for ordinary users.
  Repeat the same install after an interruption; do not remove the lock,
  recovery files or completed members. Never overwrite a conflicting snapshot.

Use offline:
  taf-squidpy squidpy-data verify
  taf-squidpy python -c '"import squidpy as sq; print(sq.datasets.visium_fluo_adata_crop().shape)"'
  Discovery mounts the first selected library at /datasets/squidpy read-only:
  explicit TAFFISH_SQUIDPY_DATASET_PATH, then the personal path above, then
  /usr/local/share/taffish/datasets/squidpy and /opt/taffish/datasets/squidpy.
  A bad selected library fails; no other library is silently substituted.
  For a path with spaces, set TAFFISH_SQUIDPY_DATASET_AUTO_MOUNT=0 and use
  the same backend bind syntax above with '$LIB:/datasets/squidpy:ro'.
  An absent dataset fails without downloading. For names outside the reviewed
  fetch list, supply --source-dir and --rights-file with authorized local files.
  For sq.gr.ligrec, pass interactions= with source/target columns in a local
  DataFrame. No live OmniPath table is selected for you. For a reusable table:
  Use the following local example with a synthetic table and rights notice.
  Choose a new tiny.json path. Redirection can overwrite a file even on error.
  taf-squidpy squidpy-data pin-table --id tiny --file interactions.tsv --url https://example.invalid/immutable/interactions.tsv --rights-file NOTICE.txt > tiny.json
  Check success and the recipe. Put the same table in inputs/interactions.tsv.
  With the install bind and discovery off, run:
  taf-squidpy squidpy-data install --table-recipe tiny.json --source-dir inputs
  Verify before use. The example.invalid address is for offline import only.
  See README for table recipes and explicitly enabled private online caches.

Help:
  taf-squidpy --help                 Installed usage help
  taf-squidpy --version              Wrapper version
  taf-squidpy squidpy-data --help    Resource helper commands
  https://github.com/taffish/squidpy
