# cellsnp-lite modifications: transcriptome BAM + loose read filtering

These local changes make `cellsnp-lite` (the C reimplementation of cellSNP) behave like
the Python `cellSNP` for two use cases needed by the SHAPE-MAP / rRNA pipeline:

1. **Accept a BAM aligned to a transcriptome** (references are transcripts/genes such as
   `18S`, `28S`, `MT-RNR1`, … — not chromosomes `1..22`).
2. **Loosen read filtering** so that essentially every covered position is reported
   (matching the Python command `--minLEN 0 --minMAPQ 0 --maxFLAG 4096`).

## What changed

### 1. `--chrom ALL_IN_BAM` (transcriptome support)
Previously `--chrom` only accepted an explicit comma-separated list (defaulting to `1..22`).
Passing thousands of transcript names on the command line is impractical.

- New sentinel value: `--chrom ALL_IN_BAM` (alias `--chrom ALL`).
  cellsnp-lite reads **all reference names from the first input BAM/SAM/CRAM header**
  and pileups every one of them. This mirrors cellSNP's `--chrom ALL_IN_BAM`.
- Files touched: `src/csp.h` (new field `use_all_chrom`), `src/cellsnp.c`
  (new helper `load_chroms_from_bam()`, arg parsing in `case 1`, wiring in `check_args()`).

### 2. `--maxFLAG INT` (loose filtering, Python-cellSNP style)
The `--maxFLAG` option (present in Python cellSNP, previously commented out in cellsnp-lite)
is re-enabled.

- Semantics match Python cellSNP exactly: **skip reads whose FLAG value is greater than
  `INT`** (`if (flag > maxFLAG) skip`). Negative (default) = disabled.
- When `--maxFLAG` is given and `--exclFLAG` is *not*, cellsnp-lite's default FLAG **bitmask**
  filter (which drops SECONDARY/QCFAIL/DUP) is disabled, so duplicates/secondary reads are
  kept — reproducing cellSNP's loose behaviour. Set `--exclFLAG` explicitly to override.
- Files touched: `src/csp.h` (field `max_flag`), `src/cellsnp.c` (init, arg parsing `case 10`,
  `rflag_filter` defaulting, usage text), `src/csp_pileup.c` (`mp_func`), `src/csp_fetch.c`.

`--minMAPQ 0` and `--minLEN 0` already fully disable the MAPQ and mapped-length filters in
stock cellsnp-lite, so no change was needed there.

## Build

Configured against the htslib inside the `cellsnp` conda env (shared lib, so the link is clean):

```bash
cd /home/users/astar/gis/linxy/code/cellsnp-lite
HTS=/home/users/astar/gis/linxy/scratch/miniforge3/envs/cellsnp
./configure --with-htslib=system CPPFLAGS="-I$HTS/include" \
            LDFLAGS="-L$HTS/lib -Wl,-rpath,$HTS/lib"
make -j4          # if make tries to re-run automake: touch aclocal.m4 configure Makefile.in conf.h.in conf.h config.status Makefile
```

Produces `./cellsnp-lite`. Run with `LD_LIBRARY_PATH=$HTS/lib` (or rely on the baked rpath).

## Usage (equivalent of the pipeline's Python cellSNP command)

```bash
LD_LIBRARY_PATH=$HTS/lib ./cellsnp-lite \
  -s SAMPLE_dedup.bam -b whitelist.txt -O OUTDIR -p 8 \
  --minCOUNT 1 --chrom ALL_IN_BAM --UMItag None \
  --minLEN 0 --minMAPQ 0 --maxFLAG 4096 --cellTAG CB
```

The input BAM must be coordinate-sorted and indexed (`samtools index`).

## Validation vs Python cellSNP

Tested on `SNUCROP_N_tsoR_1_filter40_dedup.subsampled.bam` (19,228 transcriptome references,
62,700 reads, 2,707 barcodes, cell tag `CB`).

- `--chrom ALL_IN_BAM` correctly loads all 19,228 references from the header.
- On the rRNA references (`18S`, `MT-RNR1`, `MT-RNR2`) both tools report the **same set of
  positions** (18S: 1826, MT-RNR1: 954, MT-RNR2: 1559) with the **same REF/ALT** alleles.
- Aggregate AD/DP match at ~95% of positions. Where they differ, cellsnp-lite reports a
  slightly **higher** depth (never lower) — it counts a few edge/`N`-base reads that Python
  drops. This is stock cellsnp-lite pileup behaviour (unrelated to these edits) and is
  consistent with the goal of *looser* filtering.

### Note on `N` bases
cellsnp-lite counts a read's base at a position even when that base is `N` (or when the
position falls just past the read's sequence, where it is treated as `N`), and can even infer
`N` as the ALT allele. Python cellSNP excludes `N`. If exact parity with cellSNP is required
for mutation-rate/reactivity work, `N` bases could be skipped in `pileup_read()`
(`src/csp_pileup.c`) and the fetch resolver (`src/csp_fetch.c`) — not done here because it
would make cellsnp-lite *stricter*, opposite to the loose-filtering request.

### Note on speed
With ~19k tiny references, cellsnp-lite (like Python cellSNP) spawns one job and one set of
temp files per reference, so the whole-transcriptome run is I/O-bound in the merge step.
Restricting `--chrom` to the references of interest (e.g. `18S,MT-RNR1,MT-RNR2`) runs in
seconds and is recommended when only rRNA is needed.
