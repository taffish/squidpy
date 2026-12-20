# Squidpy for TAFFISH

Run spatial graph statistics, ligand–receptor permutations and microscopy image analysis with the official [Squidpy 1.8.5 release](https://github.com/scverse/squidpy/releases/tag/v1.8.5). This tool packages Python 3.13.18 and the official `leiden` and CPU `jax` extras. There is no upstream `squidpy` executable.

## Install and run

```sh
taf install squidpy 1.8.5-r1
taf-squidpy --help
taf-squidpy python analysis.py
taf-squidpy python "'scripts/spatial analysis.py'"
```

The working directory is mounted by the wrapper. Automatic command mode reconstructs a shell command. Pass literal inner quotes for an argument containing spaces. With a local AnnData object containing coordinates in `obsm["spatial"]`, save the following as `analysis.py`. Choose a fresh output path first. H5AD writers can replace existing results. Keep site initialization enabled. The Python `-S` switch bypasses the resource adapter and can hide installed packages. Wrapper history may log command arguments, so keep secrets out of the command line.

```python
import anndata as ad
import squidpy as sq

adata = ad.read_h5ad("local-input.h5ad")
sq.gr.spatial_neighbors_grid(adata, n_neighs=6)
sq.gr.spatial_autocorr(adata, mode="moran")
adata.write_h5ad("result.h5ad")
```

Use scripts to select H5AD, TIFF, Zarr/SpatialData, tables and output files. Version 1.8.5 supports per-cell features (`sq.experimental.im.calculate_image_features`), conditional/COZI neighborhood enrichment and experimental image registration. Use `rng=` for seeded permutations. `cp_measure`, Scanpy, SpatialData, spatialdata-plot and SpatialLeiden are in the image. Matplotlib uses headless Agg. Write PNG/SVG/PDF to the working directory. For a desktop viewer use the separate [TAFFISH SpatialData app](https://github.com/taffish/spatialdata). This package does not start a GUI, Jupyter server or GPU service.

For Squidpy plotting methods that accept `save=`, relative names are placed under `scanpy.settings.figdir`. Pass an absolute path, such as `Path("results/image.png").resolve()`, to select the exact project output location.

## Choose an analysis

Run `taf-squidpy python /opt/squidpy/share/testdata/squidpy_smoke.py graph example` in an empty working directory. Change the mode and directory to try each example. Each example creates a fresh directory and refuses an existing one. A failure may leave partial outputs. These synthetic examples illustrate API use and require no external data.

| Mode | What it exercises | Files to inspect |
| --- | --- | --- |
| `graph` | Grid graph, neighborhood enrichment, Moran’s I, centrality, SpatialLeiden, landmark and CPU STalign point fits | `squidpy_graph.h5ad`, `moran.tsv`, `centrality.tsv`, `versions.tsv`, `nhood_enrichment.png`, `aligned.tsv` |
| `ligrec` | Local source/target interaction table and permutations | `local-interactions.tsv`, `ligrec-means.tsv`, `ligrec-pvalues.tsv`, `ligrec-summary.tsv` |
| `image` | TIFF loading, smoothing, watershed and reload | `input.tiff`, `image.png`, `image.zarr` for the smoothed image, `image-summary.tsv` for a segmentation check |
| `features` | Per-cell measurements and grayscale reader comparisons | `features.h5ad`, `gray*.tiff`, `float-*.tiff` for 8-, 12- and 16-bit cases |

### Read the two-region graph

In the `graph` example, Squidpy 1.8.5 draws `sq.pl.nhood_enrichment` on a one-inch square by default. Ten colorbar labels overlap in `nhood_enrichment.png`. A higher DPI retains the overlap, and an export without a tight bounding box can clip labels. Read the values from the H5AD file. Use both a larger figure and a tight bounding box for the new PNG. Choose a fresh destination before saving.

```python
from pathlib import Path

import anndata as ad
import matplotlib.pyplot as plt
import squidpy as sq

adata = ad.read_h5ad("example/squidpy_graph.h5ad")
print(adata.obs["region"].cat.categories)
print(adata.uns["region_nhood_enrichment"]["zscore"])
sq.pl.nhood_enrichment(adata, cluster_key="region", figsize=(5, 4))
plt.savefig(Path("new-graph.png"), bbox_inches="tight")
plt.close()
```

### Analyze another project

For real registration, match query and reference landmarks by row in `sq.experimental.tl.align_landmarks(ref, query)`. With two coordinate arrays it returns a transformation matrix. The experimental STalign APIs fit points, images or volumes. The sample performs one point-fit iteration to check the interface. Review the fitting schedule, precision, memory requirements and coordinates before using an alignment. Image intensity features now support channel-wise scaling before cp-measure. Compare scaling, labels and tile boundaries before combining results with older versions. Check the [upstream release notes](https://github.com/scverse/squidpy/releases/tag/v1.8.5) for the detailed changes.

## Choose a resource

No datasets, models, database dumps, OmniPath snapshots or credentials are bundled. Your own project files need no managed library. For a reusable example, select a name with `taf-squidpy squidpy-data catalog`. Preview `install --dataset NAME --dry-run`. A Visium count/spatial member and its optional `--hires` variant are separate snapshots. Preview lists sources, expected bytes (or why unknown), SHA-256, rights, destination and free-space reserve. Allocate space for both verified transport bytes and the installed copy, plus scratch for analysis and unpacking.

The registry is the YAML inside the fixed Squidpy wheel. Only the reviewed [10x Visium fluorescent section 2 dataset](https://www.10xgenomics.com/datasets/adult-mouse-brain-section-2-coronal-stains-dapi-anti-gfap-anti-neu-n-1-standard-1-1-0) and its registered Squidpy derivatives permit a managed public fetch. The approved names are `visium_fluo_adata_crop`, `visium_fluo_adata`, `visium_fluo_image_crop`, and `V1_Adult_Mouse_Brain_Coronal_Section_2`. Retain source attribution under CC BY 4.0. For other entries review the provider's terms (including shared/site use), obtain the named files yourself, and use `--source-dir` with `--rights-file`. A missing upstream digest can only be pinned from authorized local bytes. Such a digest identifies your copy. No bulk mirror or redistribution permission is implied.

### Install once for read-only use

Use a dedicated new directory owned by the installer, mode 0755. For a personal installation use `$HOME/.local/share/taffish/datasets/squidpy`. For a system installation the administrator prepares `/usr/local/share/taffish/datasets/squidpy` (or `/opt/taffish/datasets/squidpy`) **once**, using their own authorized container runtime. Ordinary users do not need to install or write to it. Do not chmod a shared parent or an unrelated data directory.

The three equivalent preparation commands are shown in `taf-squidpy --help`. Only the installer mounts the library read-write at `/dataset-install`. Disable automatic discovery during installation. Subsequent Python processes check the entire selected library before loading it. A read-only bind at `/datasets/squidpy` is required. Explicit `TAFFISH_SQUIDPY_DATASET_PATH` wins, followed by personal, system and /opt. An invalid higher-priority root does not fall through. A valid root symlink resolves to its physical directory. A broken link is an error. To process unrelated local files, set `TAFFISH_SQUIDPY_DATASET_AUTO_MOUNT=0`. For spaces use a quoted manual bind. Avoid paths that contain mount delimiters such as colons.

```sh
export TAFFISH_SQUIDPY_DATASET_AUTO_MOUNT=0
LIB="/absolute/path with spaces/squidpy"
TAFFISH_CONTAINER_BACKEND=docker TAFFISH_DOCKER_RUN_ARGS="-v '$LIB:/datasets/squidpy:ro'" taf-squidpy squidpy-data verify
TAFFISH_CONTAINER_BACKEND=podman TAFFISH_PODMAN_RUN_ARGS="--userns keep-id -v '$LIB:/datasets/squidpy:ro'" taf-squidpy squidpy-data verify
TAFFISH_CONTAINER_BACKEND=apptainer TAFFISH_APPTAINER_RUN_ARGS="--bind '$LIB:/datasets/squidpy:ro'" taf-squidpy squidpy-data verify
unset TAFFISH_SQUIDPY_DATASET_AUTO_MOUNT
```

Each published member contains its file list, URLs, SHA-256, sizes, rights notice and READY fingerprint. Installation, idempotent reuse and discovery validate every installed member. An interruption leaves valid members intact. Repeat the identical command. A partial file in private storage can resume on a range-capable HTTPS source or from identical local bytes. A persistent lock filename does not mean a live process holds the kernel lock. On checksum, ownership or conflicting-recipe failure, stop and inspect the named object. Keep the lock, existing members and recovery data. Restore the authorized bytes or install in a new dedicated root. Per-user plotting/JIT and archive extraction use private scratch space.

### Local ligand–receptor tables

Pass a DataFrame with source and target columns to `sq.gr.ligrec(..., interactions=table)`. Leaving it unspecified fails before the upstream default OmniPath lookup. [OmniPath](https://omnipathdb.org/) integrates sources with different terms. Review the provider's actual rights and intended use. Never put credentials, private source URLs, or license keys into a shareable recipe. A private local file can be read without a recipe. For a local example use a synthetic table and a rights notice. Choose a fresh file name before redirecting. The shell can truncate an existing JSON file even if the command fails.

```sh
taf-squidpy squidpy-data pin-table --id tiny --file interactions.tsv --url https://example.invalid/immutable/interactions.tsv --rights-file NOTICE.txt > tiny.json
```

Use the reserved URL only for this offline example. Check the exit status and JSON first. Put a copy of the exact table in `inputs/interactions.tsv`. With the installation bind above and discovery off, run `taf-squidpy squidpy-data install --table-recipe tiny.json --source-dir inputs`. For a real table, use a fresh ID and a reviewed notice. Replace the URL with its fixed public HTTPS origin and run the pin command again to a fresh file. Use `--fetch` only for an authorized download using this new recipe. The local example makes the table available at `/datasets/squidpy/table.tiny/interactions.tsv` during analysis. Use `pandas.read_csv(path, sep="\t")`. The helper verifies identity and transport. Review the scientific meaning separately.

### Optional private example cache

Prefer verified installation. To deliberately use the upstream example downloader in a **separate private cache**, choose a dataset you may obtain and use, create an empty directory you own with mode 0700, disable discovery, and pass the opt-in **into the container**. The following example loads the 10x fluorescent crop. Choose one backend and keep the writable cache separate from prepared libraries. A successful run prints `(704, 16562)`.

```sh
CACHE="$HOME/.cache/squidpy-online"
mkdir -p "$CACHE" && chmod 0700 "$CACHE"
export TAFFISH_SQUIDPY_DATASET_AUTO_MOUNT=0
TAFFISH_CONTAINER_BACKEND=docker TAFFISH_DOCKER_RUN_ARGS="--user $(id -u):$(id -g) --env TAFFISH_SQUIDPY_ALLOW_NETWORK=1 -v '$CACHE:/squidpy-network:rw'" taf-squidpy python -c "'import squidpy as sq; a=sq.datasets.visium_fluo_adata_crop(); assert a.shape==(704,16562); print(a.shape)'"
TAFFISH_CONTAINER_BACKEND=podman TAFFISH_PODMAN_RUN_ARGS="--userns keep-id --user $(id -u):$(id -g) --env TAFFISH_SQUIDPY_ALLOW_NETWORK=1 -v '$CACHE:/squidpy-network:rw'" taf-squidpy python -c "'import squidpy as sq; a=sq.datasets.visium_fluo_adata_crop(); assert a.shape==(704,16562); print(a.shape)'"
TAFFISH_CONTAINER_BACKEND=apptainer TAFFISH_APPTAINER_RUN_ARGS="--env TAFFISH_SQUIDPY_ALLOW_NETWORK=1 --bind '$CACHE:/squidpy-network:rw'" taf-squidpy python -c "'import squidpy as sq; a=sq.datasets.visium_fluo_adata_crop(); assert a.shape==(704,16562); print(a.shape)'"
unset TAFFISH_SQUIDPY_DATASET_AUTO_MOUNT
```

This opt-in changes example acquisition only. Arbitrary Python code can still make network requests. Dataset terms continue to apply, and implicit OmniPath calls remain disabled. Consult site network policy for remote object stores. Use local files or a verified read-only installation for repeatable offline operation.

## Packaging and attribution

The image `ghcr.io/taffish/squidpy:1.8.5-r1` runs natively on Linux amd64 and arm64. The official Squidpy wheel is unmodified. The packaged site initialization redirects dataset reads and prevents implicit OmniPath acquisition. The upstream library removed its direct centrosome requirement. `cp-measure 0.4.2` requires centrosome, whose current official release caps Pillow below 12 ([upstream issue #136](https://github.com/CellProfiler/centrosome/issues/136)). This app builds the explicitly marked dependency `centrosome 1.3.4+taffish.1`. Its metadata pins Pillow 13.0.0, its grayscale reader uses current byte APIs and the declared byte order, and it passes 8-bit L pixels to the floating-point fitter without changing their 0–255 values. Background fitting, normalization and all Squidpy numerical routines are unchanged. TAFFISH maintains this compatibility patch downstream. Both centrosome and mahotas are compiled for the target CPU.

CPU JAX and jaxlib add native libraries for STalign. The runtime keeps the libraries used by spatial, geospatial and image APIs, including llvmlite, PyArrow, Pyogrio, SciPy, imagecodecs and the new native extensions. The compiler toolchain and download cache stay in the build environment.

Fixed sources, constraints, installed versions, patch and third-party notices are under `/opt/squidpy/share/doc/squidpy`. The multistage build removes selected dependency test suites, development headers, static archives, debug files and bytecode. Runtime imports such as `mahotas.tests` are preserved. Rebuilds still depend on the availability of Python and Debian packages. OpenBLAS and OpenMP default to one thread. JAX can use additional threads. Plan RAM, scratch and output space for your image size and permutation count. The small checks below verify the interfaces. Validate scientific results and production workloads separately.

TAFFISH packaging uses Apache-2.0. Squidpy uses BSD-3-Clause. The image retains upstream notices, including the MIT license for cp-measure and the BSD license for centrosome. Dataset terms are separate. Cite Palla et al., *Nature Methods* 19, 171–178 (2022), [doi:10.1038/s41592-021-01358-2](https://doi.org/10.1038/s41592-021-01358-2). See also the [Squidpy user guide](https://squidpy.scverse.org/).

## Runtime checks

Both images were built natively. Docker reports 1,651,845,534 bytes on amd64 and 1,701,804,422 bytes on arm64 before compression. Allow more space for image layers, separate SIF copies, JIT compilation, data and outputs.

| Native Linux target | Backends checked | Checks |
| --- | --- | --- |
| amd64 | Docker, rootless Podman, Apptainer | Fresh offline commands and wrapper runs, with a read-only SIF built from the same Docker archive |
| arm64 on Apple silicon | Docker, rootless Podman | Fresh offline commands and wrapper runs in Linux VMs |

Docker and Podman also ran the same commands as an unprivileged user with a read-only root and writable temporary space. Each wrapper ran the four synthetic examples. The checks included output inspection, quoted arguments, exit codes, read-only library access, local imports, failed writes, interruption, resumption and checksum rejection. All three amd64 backends also read the verified 10x fluorescent crop from a prepared library offline. The synthetic graph example runs one STalign iteration and checks dimensions and finite values only. Validate convergence and coordinate conventions with your own inputs.

On this small graph, the sign of one PCA axis and its corresponding loadings differed between the amd64 and arm64 Docker runs. The pairwise distances and reconstructed PCA projection agreed to within 7 × 10⁻¹⁴. One coordinate in `aligned.tsv` differed by about 3 × 10⁻⁸. Compare PCA axes with their loadings and use suitable numeric tolerances when checking results across CPUs. These observations apply only to this example.
