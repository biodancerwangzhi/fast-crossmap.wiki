# Advanced Usage

Complete reference for FastCrossMap commands, options, threading and measured
performance.

---

## 1. Command-Line Reference

```
fast-crossmap [--compat-mode <MODE>] <SUBCOMMAND> [OPTIONS]
```

| Global option | Description |
|---------------|-------------|
| `--compat-mode <MODE>` | `improved` (default) or `strict` (CrossMap-identical) |
| `-h, --help` | Print help |
| `-V, --version` | Print version |

### Common subcommand options

| Option | Applies to | Description |
|--------|-----------|-------------|
| `-t, --threads <N>` | every format **except `region`** | Worker threads; default `1`, `0` = all cores |
| `--chromid <MODE>` | every format | Chromosome naming: `a` as-is (default), `s` short (`1`), `l` long (`chr1`) |
| `--no-comp-allele` | `vcf`, `gvcf` | Keep variants whose REF equals ALT after liftover (default: they are filtered out) |
| `-r, --ratio <F>` | `region` | Minimum mapping ratio, default `0.85` |
| `-b, --build <NAME>` | `maf` | Target genome build name (required), e.g. `hg38`, `GRCh38` |

`-t 1` is the default, and it is the setting every published benchmark compares
at, because CrossMap has no threading.

---

## 2. Format-Specific Usage

### BED

```bash
fast-crossmap bed [OPTIONS] <CHAIN> <INPUT> [OUTPUT]
fast-crossmap bed -t 4 hg19ToHg38.chain.gz input.bed.gz output.bed
```

Handles BED3, BED6 and BED12; extra columns are carried through unchanged.
Writes `<OUTPUT>.unmap` alongside.

### BAM / SAM

```bash
fast-crossmap bam [OPTIONS] <CHAIN> <INPUT> <OUTPUT>
```

One subcommand serves both; BAM and SAM are told apart by content, not by the
file name, so `input.sam` works as well as `input.bam`. Works on Linux, macOS
**and Windows** — the backend is pure Rust, with no `libhts` or C toolchain.

There is no `.unmap` file for this format; the per-category breakdown CrossMap
prints (UU / UN / UM / MM / MU / MN / NN / NU / NM, plus the single-end classes)
goes to stderr instead, so the counts can be reconciled against CrossMap's own
report.

### VCF

```bash
fast-crossmap vcf [OPTIONS] <CHAIN> <INPUT> <REFGENOME> [OUTPUT]
fast-crossmap vcf -t 4 --no-comp-allele chain.gz input.vcf hg38.fa output.vcf
```

`<REFGENOME>` is required — see section 6. A `.gz` input is decompressed on the
fly.

### GVCF

```bash
fast-crossmap gvcf [OPTIONS] <CHAIN> <INPUT> <REFGENOME> [OUTPUT]
```

Special handling: non-variant blocks (records carrying `END=`) keep their
original `REF` allele, while true variant records get a fresh `REF` fetched from
the target reference. A `.gz` input is decompressed on the fly.

### GFF / GTF

```bash
fast-crossmap gff [OPTIONS] <CHAIN> <INPUT> [OUTPUT]
fast-crossmap gff chain.gz genes.gff3 genes.hg38.gff3
```

GFF3 and GTF are both accepted; the format is detected from the file.

One deliberate difference from CrossMap: when a record maps only over part of its
span, CrossMap emits it to **both** the main output and the `.unmap` file (a
side effect of how its size check is nested), while FastCrossMap writes it once,
to `.unmap` only. On GENCODE GRCh37 this is 26 records out of ~300k — 0.009% —
and the two `.unmap` files are byte-identical. `--compat-mode strict` does not
reproduce the double-write.

### Wiggle / bedGraph

```bash
fast-crossmap wig [OPTIONS] <CHAIN> <INPUT> [OUTPUT_PREFIX]
fast-crossmap wig chain.gz input.wig out          # → out.wig, out.unmap.wig
```

The positional `OUTPUT` is a **prefix**, not a filename: `<prefix>.wig` and
`<prefix>.unmap.wig` are written. Overlapping or adjacent equal-valued intervals
are merged, and the result is grouped by chromosome in lexicographic order —
the same order CrossMap produces.

### BigWig

```bash
fast-crossmap bigwig [OPTIONS] <CHAIN> <INPUT> [OUTPUT_PREFIX]
fast-crossmap bigwig chain.gz input.bw out        # → out.bw, out.unmap.bedGraph
```

Also a prefix. BigWig output goes through a bedGraph round-trip and is written
with `bigtools`.

### MAF

```bash
fast-crossmap maf [OPTIONS] <CHAIN> <INPUT> <REFGENOME> -b <BUILD> [OUTPUT]
fast-crossmap maf chain.gz input.maf hg38.fa -b hg38 output.maf
```

Requires the target reference FASTA *and* the target build name, because MAF
records name the assembly their coordinates belong to.

### Region

```bash
fast-crossmap region [OPTIONS] <CHAIN> <INPUT> [OUTPUT] [-r <RATIO>]
```

For regions too large to map exactly, partial mappings are accepted as long as at
least `-r` of the region's bases are covered (default `0.85`). This is the one
subcommand with no `-t`: it is a single-pass partial-overlap scan.

---

## 3. Multi-threading

`-t N` parallelises **the per-record coordinate mapping only**. Parsing, merging
and output stay on one thread and in input order, which is why the thread count
can never change the bytes written. `-t 0` resolves to every available core.

### Measured scaling

Speedup against `-t 1` on the same input (median of 5 runs, 24-core machine):

| Format | 2 | 4 | 8 | 16 | Best |
|--------|--:|--:|--:|---:|------|
| BED | 1.34x | 2.61x | **4.51x** | 4.62x | 16 |
| GFF | 1.82x | 2.44x | **2.73x** | 2.34x | 8 |
| BAM | 1.75x | **2.28x** | 1.82x | 1.64x | 4 |
| VCF | 1.69x | 1.71x | **1.82x** | 1.73x | 8 |
| SAM | **1.59x** | 1.52x | 1.41x | 1.33x | 2 |
| MAF | 1.07x | 1.23x | 1.31x | **1.45x** | 16 |
| Wiggle | 1.11x | 1.23x | 1.34x | **1.42x** | 16 |
| BigWig | 1.08x | 1.18x | 1.26x | **1.32x** | 16 |

Two things follow from that table:

- **BED benefits most** and keeps improving to 16 threads. It is the one format
  where the per-record mapping dominates the runtime.
- **Wiggle/BigWig/MAF barely move** (1.3–1.5x at 16 threads). Their runtime is
  dominated by parsing, merging and I/O, not by the interval lookup, so the
  parallel fraction is small and more cores cannot lift the curve. The limit is
  the serial fraction, not disk — parallelising the read/merge/write stages is
  not implemented.

### Suggested thread counts

| Input size | Threads |
|------------|---------|
| < 100 MB | 1–2 |
| 100 MB – 1 GB | 4 |
| 1 – 5 GB | 8 |
| > 5 GB | 8–16 |

### Memory cost of threading

Threads do increase memory, and the effect is format-dependent. For BAM on the
1.3 GB K562 file: **14.5 MB at `-t 1`, 49.2 MB at `-t 4`, 73.7 MB at `-t 8`** —
still two orders of magnitude below CrossMap's 910 MB. BED stays flat at ~12 MB
regardless. If you are memory-constrained, keep `-t 1`.

---

## 4. Compatibility Mode

```bash
fast-crossmap --compat-mode strict bed chain.gz input.bed output.bed
```

| Aspect | `strict` | `improved` (default) |
|--------|----------|----------------------|
| CrossMap compatibility | 100% | ~99.9% |
| Speed | fast | faster |
| Use when | reproducing published results, diffing against CrossMap | new analyses |

`strict` reproduces CrossMap's behaviour on the edge cases — partial mappings,
records spanning a chain gap, ambiguous multi-mapping — so its output can be
diffed byte-for-byte against CrossMap's.

---

## 5. Performance Comparison

### Speed, single-threaded (vs CrossMap)

Medians over each format's datasets. `Speedup` is the median of the per-dataset
paired ratios, which is the statistic the paper quotes.

| Format | Datasets | FastCrossMap | CrossMap | Speedup | liftOver | FastRemap |
|--------|:--------:|-------------:|---------:|:-------:|---------:|----------:|
| Wiggle | 5 | 71.9 s | 946.6 s | **13.1x** | — | — |
| BAM | 4 | 35.6 s | 462.3 s | **12.7x** | — | 51.0 s |
| BED | 5 | 0.18 s | 2.00 s | **10.8x** | 1.56 s | 0.69 s |
| SAM | 4 | 35.9 s | 315.8 s | 8.7x | — | 62.3 s |
| BigWig | 5 | 103.6 s | 878.5 s | 8.5x | — | — |
| MAF | 5 | 0.80 s | 4.85 s | 6.1x | — | — |
| GFF | 5 | 3.06 s | 19.1 s | 5.7x | 15.0 s | — |
| VCF | 5 | 129.5 s | 405.2 s | 3.1x | — | — |

### Peak memory, single-threaded (vs CrossMap)

| Format | Datasets | FastCrossMap | CrossMap | Reduction |
|--------|:--------:|-------------:|---------:|:---------:|
| BAM | 4 | 14.5 MB | 910.4 MB | **63.2x** |
| BigWig | 5 | 1,097 MB | 5,150 MB | 4.8x |
| Wiggle | 5 | 1,098 MB | 4,784 MB | 4.5x |
| BED | 5 | 11.7 MB | 48.1 MB | 4.1x |
| SAM | 4 | 16.6 MB | 49.3 MB | 3.0x |
| GFF | 5 | 16.6 MB | 48.6 MB | 2.9x |
| VCF | 5 | 16.7 MB | 48.6 MB | 2.9x |
| MAF | 5 | 24.3 MB | 48.5 MB | 2.0x |

Every format is streamed: FastCrossMap never holds the whole input in memory, so
peak usage tracks the largest single chromosome rather than the file size. That
is why BED, VCF, GFF, SAM and BAM sit at a flat ~12–25 MB no matter how large the
input is. CrossMap stays near a 48 MB floor and scales with the input, which is
where the 63x on BAM comes from.

> Note that CrossMap's BAM figure includes the `samtools sort` it runs
> internally, which is why BAM shows 63x where SAM shows 3x on the same reads.

### Feature comparison

| Feature | FastCrossMap | CrossMap | liftOver | FastRemap |
|---------|:------------:|:--------:|:--------:|:---------:|
| BED | ✅ | ✅ | ✅ | ✅ |
| BAM/SAM | ✅ | ✅ | ❌ | ✅ |
| VCF / GVCF | ✅ | ✅ | ❌ | ❌ |
| GFF/GTF | ✅ | ✅ | ✅ | ❌ |
| Wiggle / BigWig | ✅ | ✅ | ❌ | ❌ |
| MAF | ✅ | ✅ | ❌ | ❌ |
| User-controlled `-t` | ✅ | ❌ | ❌ | ❌ (fixed 4) |
| Compressed chain / input | ✅ | ✅ | ✅ | ❌ |
| Windows binaries | ✅ | ⚠️ | ❌ | ❌ |

---

## 6. Why a Reference Genome Is Required (VCF / GVCF / MAF)

Moving a variant's coordinate usually changes which base sits there, so the
record's `REF` allele has to be refreshed or the output file is invalid against
the target assembly:

1. **Original**: `chr1:1000` in hg19, `REF=A`
2. **After liftover**: `chr1:2000` in hg38
3. **New `REF`**: fetched from `hg38.fa` at position 2000

The FASTA is read by random access, so supplying a 3 GB genome does not cost
3 GB of RAM.

---

## 7. Output and Scratch Files

- **Determinism.** Output is byte-identical for every thread count. This is
  checked in CI-style by `paper/11_benchmark_threads.sh` and
  `paper/12_check_determinism.sh`.
- **Wiggle and BigWig scratch files.** These two formats spool each record to a
  temporary file next to the output (`<prefix>.tmp.mapped`, `<prefix>.tmp.unmapped`)
  so that memory stays bounded by one chromosome. They are deleted on exit; if a
  run is killed mid-way they are left behind and can simply be removed.
- **Compression.** Chain files may be plain, `.gz` or `.bz2`, detected by
  extension or by magic bytes. Of the input formats, only **VCF and GVCF** read
  `.gz` directly; decompress any other input first (`gunzip input.bed.gz`), which
  is what the benchmark scripts in `paper/` do.

---

## Next Steps

- [FAQ](FAQ) — common questions and troubleshooting
- [Contributing](Contributing) — how to contribute
