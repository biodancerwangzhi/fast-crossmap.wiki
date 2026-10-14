# Quick Start

From nothing to a verified conversion in five minutes.

## Step 1: Install

Pick one — see [Installation](Installation) for the details:

```bash
cargo install fast-crossmap                 # crates.io (needs Rust)
# or grab a pre-built binary from the Releases page (no toolchain)
# or: git clone … && cargo build --release
```

## Step 2: Verify the Build

The repository ships `paper/sample_data/`: a 100-record real-data slice per
format plus the FastCrossMap output committed for each one. Verify a build by
`diff` rather than by eye. From the repository root:

```bash
BIN=./target/release/fast-crossmap          # or just `fast-crossmap` if on PATH
CHAIN=paper/sample_data/hg19ToHg38.over.chain.gz
IN=paper/sample_data/input
GOLD=paper/sample_data/output

# BED
$BIN bed  $CHAIN $IN/sample.bed   out.bed
diff out.bed   $GOLD/sample_hg38.bed        # silent == correct

# SAM (through the `bam` subcommand — one alignment path serves BAM and SAM)
$BIN bam  $CHAIN $IN/sample.sam   out.sam
diff out.sam   $GOLD/sample_hg38.sam
```

Each run reports `100` records, all mapped, and both `diff`s print nothing.
GFF, Wiggle and BigWig verify the same way:

```bash
$BIN gff  $CHAIN $IN/sample.gff3  out.gff3
diff out.gff3   $GOLD/sample_hg38.gff3

$BIN wig  $CHAIN $IN/sample.wig   out          # note: output is a PREFIX
diff out.wig    $GOLD/sample_hg38.wig.wig      # writes out.wig + out.unmap.wig

$BIN bigwig $CHAIN $IN/sample.bigWig out        # → out.bw + out.unmap.bedGraph
sha256sum out.bw $GOLD/sample_hg38.bigWig.bw    # both lines must match
```

> VCF, GVCF and MAF also update the `REF` allele, so they need a target-assembly
> FASTA as a further argument (Step 3). Every file above is in the repository, so
> the five checks run offline.

## Step 3: Download What You Need

```bash
# Chain file — hg19 → hg38 (the repository already has one for the samples)
wget https://hgdownload.soe.ucsc.edu/goldenPath/hg19/liftOver/hg19ToHg38.over.chain.gz

# Reference genome — only for VCF, GVCF and MAF
wget https://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/hg38.fa.gz
gunzip hg38.fa.gz
```

## Step 4: Convert Your Files

One command per format. `<CHAIN>` may be plain, `.gz` or `.bz2`; among the input
formats only VCF and GVCF read `.gz` directly, so decompress anything else first.

```bash
# BED (BED3 / BED6 / BED12)
fast-crossmap bed    <CHAIN> input.bed   output.bed

# BAM or SAM — same subcommand, the format is detected from the file
fast-crossmap bam    <CHAIN> input.bam   output.bam
fast-crossmap bam    <CHAIN> input.sam   output.sam

# VCF / GVCF (need the TARGET reference FASTA)
fast-crossmap vcf    <CHAIN> input.vcf   hg38.fa output.vcf
fast-crossmap gvcf   <CHAIN> input.g.vcf hg38.fa output.g.vcf

# GFF / GTF
fast-crossmap gff    <CHAIN> input.gff3  output.gff3

# Wiggle / bedGraph → the OUTPUT argument is a PREFIX, not a filename
fast-crossmap wig    <CHAIN> input.wig   output          # → output.wig

# BigWig → the OUTPUT argument is a PREFIX too
fast-crossmap bigwig <CHAIN> input.bw    output          # → output.bw

# MAF (needs the TARGET reference FASTA and the target build name)
fast-crossmap maf    <CHAIN> input.maf   hg38.fa -b hg38 output.maf

# Large regions, partial mapping allowed (-r is the minimum mapping ratio)
fast-crossmap region <CHAIN> regions.bed output.bed -r 0.85
```

All of these except `bam` accept a missing output path, in which case the result
lands in the working directory as `output.<ext>` (`bed` → `output.bed`, `wig` →
`output.bedGraph.wig`, and so on).

## Step 5: Check the Output

Every format except BAM/SAM also writes a companion `.unmap` file listing the
records that could not be placed, with the reason. Its path is the output path
with the **final extension replaced** by `<format>.unmap` — which is why a GFF
output called `output.gff3` gets `output.gff.unmap`:

| Command | Main output | Unmapped records |
|---------|-------------|------------------|
| `bed` | `output.bed` | `output.bed.unmap` |
| `bam` | `output.bam` | — (BAM/SAM report counts on stderr instead) |
| `vcf` | `output.vcf` | `output.vcf.unmap` |
| `gvcf` | `output.gvcf` | `output.gvcf.unmap` |
| `gff` | `output.gff3` | `output.gff.unmap` |
| `maf` | `output.maf` | `output.maf.unmap` |
| `wig` | `output.wig` | `output.unmap.wig` |
| `bigwig` | `output.bw` | `output.unmap.bedGraph` |
| `region` | `output.bed` | `output.bed.unmap` |

A large `.unmap` almost always means the wrong chain file direction — check that
hg19 → hg38 is using `hg19ToHg38`, not `hg38ToHg19`.

Every run also prints a summary on stderr — for the 100-record sample above:

```
=== Conversion Statistics ===
Total records:   100
Successful:      100
Failed:          0
Time elapsed:    0.04s
```

## Step 6: Add Threads

`-t N` parallelises the per-record mapping on every format except `region`.
`-t 0` means "use every core". Records are never reordered, so the thread count
cannot change the bytes written.

```bash
fast-crossmap bed -t 4 <CHAIN> input.bed output.bed
fast-crossmap bam -t 4 <CHAIN> input.bam output.bam
```

BED scales best (4.6x at 16 threads); BAM, GFF and VCF peak around 4–8 threads.
See [Advanced Usage](Advanced) for the measured curves and advice per format.

---

## Next Steps

- [Advanced Usage](Advanced) — full CLI reference, compatibility mode, benchmarks
- [FAQ](FAQ) — common questions and troubleshooting
