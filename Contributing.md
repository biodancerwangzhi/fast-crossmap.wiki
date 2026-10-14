# Contributing

Thank you for considering a contribution to FastCrossMap.

## Ways to Contribute

- Report a bug or a wrong conversion
- Suggest a feature or a new format
- Improve the documentation or the wiki
- Submit code or tests

---

## Reporting Issues

Please include:

1. `fast-crossmap --version`
2. Operating system and version
3. The exact command that failed
4. The error message, or the reason column from the `.unmap` file
5. A minimal input that reproduces it, if you can share one

A conversion that produced the wrong numbers is much easier to act on if you can
attach the smallest input plus the chain file that shows it.

---

## Development Setup

```bash
# 1. Install Rust (any recent stable; the crate builds on edition 2021)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

# 2. Clone and build
git clone https://github.com/YOUR_USERNAME/fast-crossmap.git
cd fast-crossmap
cargo build --release
./target/release/fast-crossmap --version

# 3. Run the tests
cargo test
```

### Testing

```bash
cargo test                      # whole suite
cargo test --release            # faster for the heavier integration tests
cargo test <name>               # one test
cargo test -- --nocapture       # show test output
cargo bench                     # criterion benchmarks
```

The suite includes property-based tests (`proptest`) under `tests/`. The
`crossmap_integration` tests compare against **real CrossMap** and are skipped
unless it is on your `PATH`; install it with
`conda install -c bioconda crossmap` (or `pip install CrossMap`) to run them.

`tests/data/` holds the small fixtures those tests use.

### Development Workflow

```bash
git checkout -b feature/my-feature
# ... make changes ...

cargo fmt
cargo clippy
cargo test

git commit -m "Add my feature"
git push origin feature/my-feature
```

Then open a Pull Request.

### Code Style

- Follow the usual Rust conventions; `cargo fmt` before every commit
- `cargo clippy` should be clean
- Add a test for new behaviour — a properties-style test in `tests/` when the
  behaviour is a general rule about a format

### Project Layout

```
fast-crossmap/
├── src/
│   ├── main.rs            # CLI entry point (clap)
│   ├── lib.rs             # library root
│   ├── core/
│   │   ├── chain.rs       # chain-file parsing (.chain, .gz, .bz2)
│   │   ├── index.rs       # interval index over a chain
│   │   ├── mapper.rs      # coordinate mapping + chromosome-name styles
│   │   ├── fasta.rs       # random-access reference FASTA
│   │   ├── pipeline.rs    # the ordered parallel pipeline (-t)
│   │   └── io.rs, dna.rs, error.rs
│   └── formats/
│       ├── bed.rs  bam.rs  vcf.rs  gvcf.rs
│       ├── gff.rs  wig.rs  maf.rs  region.rs
│       └── mod.rs
├── tests/                 # integration + property tests, tests/data/ fixtures
├── benches/               # criterion benchmarks
├── paper/                 # benchmark scripts, sample data, figures
└── Cargo.toml
```

### Reproducing the Benchmarks

`paper/` holds the full benchmark harness — one script per format, the figures
and the tables. `paper/README.md` documents every script and what it writes;
`paper/sample_data/` holds a small 100-record slice per format with committed
expected output, which is the fastest way to check a change has not altered a
byte of output.

---

## Documentation

Typos, clearer examples and more precise explanations are all welcome. The wiki
pages live in `.github/wiki/` in the repository and are pushed to the
GitHub wiki.

---

## License

By contributing you agree that your contributions are licensed under the MIT
License.

---

## Contact

- GitHub Issues: https://github.com/biodancerwangzhi/fast-crossmap/issues
- Email: szxszx@foxmail.com
