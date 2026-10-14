# FAQ & Troubleshooting

## General

**Q: What is FastCrossMap?**
A: A genome coordinate liftover tool written in Rust — it converts coordinates
between assemblies (hg19 → hg38, mm10 → mm39, …) across eight file formats, and
is designed as a drop-in replacement for CrossMap.

**Q: How is it different from CrossMap?**
A: 3–13x faster and 2–63x lighter on peak memory single-threaded, with
user-controlled `-t` threading on top; in `--compat-mode strict` the output
matches CrossMap's.

**Q: Which formats are supported?**
A: BED, BAM/SAM, VCF, GVCF, GFF/GTF, Wiggle, BigWig and MAF. `region` is an
extra subcommand for large regions where partial mapping is acceptable.

**Q: Do I have to install Rust?**
A: No. The pre-built binaries need no toolchain. Rust is only required for
`cargo install fast-crossmap` or a source build.

---

## Installation

**Q: Does it work on Windows?**
A: Yes, including BAM and SAM — the alignment backend is pure Rust (noodles), so
there is no C dependency and nothing to compile. A Windows x64 binary ships with
every release. WSL works too if you prefer a Linux environment.

**Q: "Command not found"?**
A: Put the binary on your PATH (`export PATH="/path/to/dir:$PATH"`), or call it
by full path.

**Q: "Permission denied"?**
A: `chmod +x fast-crossmap`.

**Q: Does it run on a modest machine?**
A: Yes. Files are streamed, never loaded whole, so peak memory is set by the
largest single chromosome rather than by the input size. A few hundred MB is
enough for a whole human-genome file. The reference FASTA used by VCF/GVCF/MAF
is read by random access, so a 3 GB genome does not cost 3 GB of RAM.

---

## Usage

**Q: Where do I get chain files?**
A: From UCSC — https://hgdownload.soe.ucsc.edu/downloads.html. FastCrossMap
accepts them plain, `.gz` or `.bz2`.

**Q: Why do VCF, GVCF and MAF need a reference genome?**
A: The coordinate moves, so the base at the new position may differ. The FASTA
is used to fetch the correct `REF` allele and keep the output valid against the
target assembly.

**Q: What is the `.unmap` file?**
A: The records that could not be placed, with the reason. Every format except
BAM/SAM writes one; BAM/SAM print per-category counts to stderr instead.

**Q: Can I use compressed input files?**
A: Chain files: yes — plain, `.gz` or `.bz2`. Input files: only VCF and GVCF
read `.gz` directly, so run `gunzip` first for anything else.

**Q: How many threads should I use?**
A: `-t N` parallelises the per-record mapping on every format except `region`;
the default is `1`. Measured best points: **BED 4.6x at 16 threads** (it scales
best and keeps improving), **GFF 2.7x at 8**, **BAM 2.3x at 4**, **VCF 1.8x at 8**,
**SAM 1.6x at 2**, and **MAF / Wiggle / BigWig only 1.3–1.5x at 16** because their
runtime is dominated by parsing, merging and I/O rather than by the mapping step.
The thread count never changes the output bytes.

---

## Performance

**Q: Why is FastCrossMap so fast?**
A: Interval lookup via `rust-lapper` (a BITS / interval-tree structure) giving
O(log n + k) queries, zero-copy parsing, a streaming architecture that never
buffers the whole file, and Rust's lack of interpreter overhead.

**Q: Does more memory get used when I use threads?**
A: It can. BAM on a 1.3 GB file is 14.5 MB at `-t 1` but 49.2 MB at `-t 4` and
73.7 MB at `-t 8` — still far below CrossMap's 910 MB on the same file. BED stays
flat at ~12 MB. If memory matters more than time, stay at `-t 1`.

**Q: Why is BAM so much lighter than CrossMap but SAM only ~3x lighter?**
A: CrossMap's BAM path runs `samtools sort` internally, and that subprocess is
counted in its peak RSS. On the same reads the SAM path, which does not sort,
shows 3x.

---

## Troubleshooting

### Many unmapped records

**Cause:** the chain file is the wrong direction, or the assemblies do not match.

**Solution:** check the direction. For hg19 → hg38 use `hg19ToHg38.over.chain.gz`,
not `hg38ToHg19.over.chain.gz`. Also confirm the input's chromosome names match
the chain's naming — if one side uses `1` and the other `chr1`, try
`--chromid l` (or `s`) to normalise.

### "Invalid BED format"

**Cause:** fewer than three columns.

**Solution:** a BED record needs at least `chrom`, `start`, `end`.

### Nothing converts, or the output is header-only

**Cause:** the chromosome/seqid names in your input do not match the names in the
chain file — common with RefSeq or Ensembl GFFs against a UCSC chain.

**Solution:** normalise the names, or pass `--chromid` to force a style. Check
the `.unmap` file: if every record is in it, this is almost always the reason.

### Many variants marked as failed (VCF)

**Cause:** the target chromosome is missing from the reference FASTA.

**Solution:** make sure the FASTA contains every chromosome the output needs —
alt contigs such as `chr1_random` may be absent from a primary-assembly file.

### Slow runs

**Solution:** raise the thread count for the formats that scale — BED and GFF
benefit most, BAM around 4 threads. Wiggle, BigWig and MAF are I/O- and
merge-bound and will not speed up much however many cores you give them.

### Leftover `.tmp.mapped` / `.tmp.unmapped` files

**Cause:** Wiggle and BigWig spool each record to a temporary file beside the
output, so memory stays bounded by one chromosome. They are deleted on exit, but
a run that was killed mid-way leaves them behind.

**Solution:** delete them — they are scratch, safe to remove, and regenerated on
the next run.

### A large `.unmap` file

**Cause:** usually the wrong chain direction, or a chromosome-naming mismatch.

**Solution:** see "Many unmapped records" above, then read the reason column in
the `.unmap` file — it names the failure category per record.

---

## Getting Help

1. Check this FAQ.
2. Search the [GitHub Issues](https://github.com/biodancerwangzhi/fast-crossmap/issues).
3. Open a new issue including:
   - `fast-crossmap --version`
   - Operating system
   - The exact command
   - The error message or the `.unmap` reason column
4. Email: szxszx@foxmail.com

---

## Next Steps

- [Advanced Usage](Advanced) — full CLI reference and benchmark tables
- [Contributing](Contributing) — how to contribute
