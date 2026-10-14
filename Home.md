# FastCrossMap Wiki

**FastCrossMap** is a high-performance genome coordinate liftover tool written in
Rust. It moves coordinates between genome assemblies (hg19 → hg38, mm10 → mm39, …)
across eight file formats, and is built as a drop-in replacement for
[CrossMap](https://crossmap.readthedocs.io/) — same commands, same output.

## 🚀 Key Features

- **3–13x faster** than CrossMap — single-threaded, all eight formats
- **2–63x less peak memory** than CrossMap — single-threaded, all eight formats
- **100% output compatibility** with CrossMap in `strict` mode
- **Multi-threading**: `-t N` on every format except `region` (`-t 0` = all cores)
- **8 formats**: BED, BAM/SAM, VCF, GVCF, GFF/GTF, Wiggle, BigWig, MAF
- **Compressed chain files**: plain, `.gz` or `.bz2`; VCF and GVCF inputs read
  `.gz` directly
- **Cross-platform**: Linux (x86_64, x86_64 static, arm64), macOS (Intel, Apple
  Silicon), Windows x64

## 📚 Documentation

| Page | Description |
|------|-------------|
| [Installation](Installation) | Pre-built binaries, crates.io, source build, chain files |
| [Quick Start](QuickStart) | Install, verify the build against the committed sample data, convert one file per format |
| [Advanced Usage](Advanced) | Full CLI reference, per-format notes, threading, compatibility mode, benchmarks |
| [FAQ](FAQ) | Common questions and troubleshooting |
| [Contributing](Contributing) | Reporting issues, development setup, project layout |

## 📊 Performance at a Glance

Every number below is single-threaded (`-t 1`) — the paper's baseline, and the
only fair one, since CrossMap has no threading. `Speedup` and `Memory` are the
**median of the per-dataset paired ratios** against CrossMap on the same input
(5 datasets per format, 4 for BAM and SAM).

| Format | Speedup vs CrossMap | Peak memory vs CrossMap |
|--------|:-------------------:|:-----------------------:|
| Wiggle | **13.1x** | 4.5x less |
| BAM | **12.7x** | **63.2x less** |
| BED | **10.8x** | 4.1x less |
| SAM | 8.7x | 3.0x less |
| BigWig | 8.5x | 4.8x less |
| MAF | 6.1x | 2.0x less |
| GFF | 5.7x | 2.9x less |
| VCF | 3.1x | 2.9x less |

Two worked examples — again the median over each format's datasets:

**BED**, 296,898 records (K562 DNase-seq):

| Tool | Threads | Time | Peak memory |
|------|:-------:|-----:|------------:|
| **FastCrossMap** | 1 | **0.18 s** | **11.7 MB** |
| FastRemap | fixed 4 | 0.69 s | 20.8 MB |
| liftOver | 1 | 1.56 s | 12.1 MB |
| CrossMap | 1 | 2.00 s | 48.1 MB |

**BAM**, 1.30 GB / 34.0M reads (K562 CTCF ChIP-seq):

| Tool | Threads | Time | Peak memory |
|------|:-------:|-----:|------------:|
| **FastCrossMap** | 1 | **35.6 s** | **14.5 MB** |
| FastRemap | fixed 4 | 51.0 s | 41.1 MB |
| CrossMap | 1 | 462.3 s | 910.4 MB |

> Absolute timings depend on the machine and the storage; re-running elsewhere
> changes the seconds but not the ordering. Full per-format tables, including
> liftOver and FastRemap, are on the [Advanced Usage](Advanced) page.

## 🔗 Links

- **Repository**: https://github.com/biodancerwangzhi/fast-crossmap
- **Releases**: https://github.com/biodancerwangzhi/fast-crossmap/releases
- **Issues**: https://github.com/biodancerwangzhi/fast-crossmap/issues
- **crates.io**: https://crates.io/crates/fast-crossmap
- **API docs**: https://docs.rs/fast-crossmap
- **Contact**: szxszx@foxmail.com

## 📖 Citation

```bibtex
@software{fastcrossmap,
  title  = {FastCrossMap: High-Performance Genome Coordinate Liftover},
  author = {Wang, Zhi},
  year   = {2026},
  url    = {https://github.com/biodancerwangzhi/fast-crossmap},
  doi    = {10.5281/zenodo.23373898}
}
```

---
**Version**: v0.7.0 | **License**: MIT
