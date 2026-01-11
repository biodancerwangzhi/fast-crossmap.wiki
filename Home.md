# FastCrossMap Wiki

Welcome to the **FastCrossMap** documentation! FastCrossMap is a high-performance genome coordinate liftover tool written in Rust.

## 🚀 Key Features

- **10-20x faster** than CrossMap (single-threaded)
- **Multi-threading support** with near-linear scalability
- **64x less memory** usage (16MB vs 1GB for BAM processing)
- **100% compatible** with CrossMap output (strict mode)
- **8 file formats** supported: BED, BAM/SAM/CRAM, VCF, GVCF, GFF/GTF, Wiggle, BigWig, MAF
- **Compressed file support**: .gz, .bz2 for both chain files and input files
- **Cross-platform**: Linux, macOS, Windows

## 📚 Documentation

### Getting Started
- [Installation Guide](Installation) - How to install FastCrossMap
- [Quick Start](Quick‐Start) - Get started in 5 minutes
- [Download Chain Files](Chain-Files) - Where to get chain files

### Usage Guides
- [BED Format](Usage-BED) - Convert BED files
- [BAM Format](Usage-BAM) - Convert BAM/SAM/CRAM files
- [VCF Format](Usage-VCF) - Convert VCF/GVCF files
- [GFF/GTF Format](Usage-GFF) - Convert gene annotation files
- [Other Formats](Usage-Other) - Wiggle, BigWig, MAF

### Advanced Topics
- [Multi-threading](Multi-threading) - Parallel processing
- [Compatibility Mode](Compatibility-Mode) - Strict vs Improved mode
- [Performance Comparison](Performance-Comparison) - Benchmarks and comparisons

### Reference
- [Command-Line Options](Command-Line-Options) - Complete CLI reference
- [FAQ](FAQ) - Frequently asked questions
- [Troubleshooting](Troubleshooting) - Common issues and solutions

### Contributing
- [Contributing Guide](Contributing) - How to contribute to FastCrossMap
- [Development Setup](Development-Setup) - Set up development environment

## 🔗 Quick Links

- **GitHub Repository**: https://github.com/biodancerwangzhi/fast-crossmap
- **Issue Tracker**: https://github.com/biodancerwangzhi/fast-crossmap/issues
- **Releases**: https://github.com/biodancerwangzhi/fast-crossmap/releases
- **License**: [MIT License](https://github.com/biodancerwangzhi/fast-crossmap/blob/main/LICENSE)

## 📊 Performance at a Glance

| Format | FastCrossMap (1T) | CrossMap | Speedup |
|--------|-------------------|----------|---------|
| BED (297K records) | 0.28s | 2.85s | **10x** |
| BAM (1.3GB) | 86s | 679s | **8x** |

| Tool | Peak Memory (BAM) |
|------|-------------------|
| FastCrossMap | 16 MB |
| CrossMap | 1,022 MB |

## 💬 Support

If you encounter any issues or have questions:

1. Check the [FAQ](FAQ) and [Troubleshooting](Troubleshooting) pages
2. Search existing [GitHub Issues](https://github.com/biodancerwangzhi/fast-crossmap/issues)
3. Open a new issue with detailed information
4. Contact: szxszx@foxmail.com

## 📖 Citation

If you use FastCrossMap in your research, please cite:

```bibtex
@software{fastcrossmap,
  title = {FastCrossMap: High-Performance Genome Coordinate Liftover},
  author = {Wang, Zhi},
  year = {2026},
  version = {0.3.0},
  url = {https://github.com/biodancerwangzhi/fast-crossmap}
}
```

---

**Version**: v0.3.0  
**Author**: Wang Zhi (szxszx@foxmail.com)  
**License**: MIT
