# Installation

## Requirements

- **OS**: Linux, macOS, or Windows
- **Toolchain**: none for the pre-built binaries; a recent stable Rust (edition
  2021) only for `cargo install` or a source build
- **Memory**: FastCrossMap streams its input and never loads a file whole, so
  peak memory is set by the largest single chromosome rather than by the input
  size — a few hundred MB is enough for a full human-genome file. VCF, GVCF and
  MAF additionally read a reference FASTA, which is accessed by random access
  and is *not* loaded into memory.

---

## Method 1: Pre-built Binaries (Recommended)

Download from the [Releases page](https://github.com/biodancerwangzhi/fast-crossmap/releases).
Asset names embed the version (`fcm-<version>-<os>-<arch>.tar.gz`), so a URL that
pins a version goes stale as soon as the next release is cut. Ask GitHub for
whatever the newest release carries instead — the command then never needs
editing:

```bash
# Linux x86_64, glibc >= 2.34
curl -sSL https://api.github.com/repos/biodancerwangzhi/fast-crossmap/releases/latest \
    | grep -o 'https://github.com/[^"]*fcm-[^"]*-linux-x86_64\.tar\.gz' \
    | head -1 | xargs -I{} curl -fLO {}
tar -xzf fcm-*-linux-x86_64.tar.gz
cd fcm-*-linux-x86_64
chmod +x fast-crossmap
./fast-crossmap --version
```

With the GitHub CLI it is shorter and equally version-free:

```bash
gh release download --repo biodancerwangzhi/fast-crossmap \
    --pattern 'fcm-*-linux-x86_64.tar.gz' --dir . --clobber
```

### Builds published for each release

| `--pattern` | Platform |
|-------------|----------|
| `fcm-*-linux-x86_64.tar.gz` | Linux x86_64, glibc >= 2.34 |
| `fcm-*-linux-x86_64-static.tar.gz` | Linux x86_64, statically linked (musl, no glibc) |
| `fcm-*-linux-arm64.tar.gz` | Linux ARM64 |
| `fcm-*-macos-x86_64.tar.gz` | macOS Intel |
| `fcm-*-macos-arm64.tar.gz` | macOS Apple Silicon |
| `fcm-*-windows-x64.zip` | Windows x64 |

Every build includes BAM/SAM support — the backend is pure Rust, so no C
toolchain or `libhts` is needed on any platform.

### Add to PATH

```bash
# Linux / macOS
sudo mv fast-crossmap /usr/local/bin/     # or any directory already on PATH
# or, permanently, for your user only:
echo 'export PATH="/path/to/fcm-dir:$PATH"' >> ~/.bashrc && source ~/.bashrc
```

---

## Method 2: crates.io

`fast-crossmap` is published on [crates.io](https://crates.io/crates/fast-crossmap),
so one command builds and installs the CLI:

```bash
cargo install fast-crossmap
fast-crossmap --version
```

The default features (`cli`, `bam`) build the binary with all eight formats. To
use the crate as a *library* instead, turn the CLI off and you pull in only the
conversion code, with no `clap` or `env_logger`:

```toml
[dependencies]
fast-crossmap = { version = "0.7", default-features = false }
```

API documentation is on [docs.rs](https://docs.rs/fast-crossmap).

---

## Method 3: Build from Source

```bash
# Install Rust if you do not have it
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

git clone https://github.com/biodancerwangzhi/fast-crossmap.git
cd fast-crossmap
cargo build --release
./target/release/fast-crossmap --version
```

Useful build variants:

```bash
cargo build --release --no-default-features    # no BAM/SAM (sheds the noodles deps)
cargo test --release                           # run the test suite
```

---

## Download Chain Files

A chain file describes how one assembly maps onto another and is required for
every conversion. UCSC publishes them:

```bash
# Human: hg19 → hg38
wget https://hgdownload.soe.ucsc.edu/goldenPath/hg19/liftOver/hg19ToHg38.over.chain.gz

# Human: hg38 → hg19
wget https://hgdownload.soe.ucsc.edu/goldenPath/hg38/liftOver/hg38ToHg19.over.chain.gz

# Mouse: mm10 → mm39
wget https://hgdownload.soe.ucsc.edu/goldenPath/mm10/liftOver/mm10ToMm39.over.chain.gz

# Mouse: mm39 → mm10
wget https://hgdownload.soe.ucsc.edu/goldenPath/mm39/liftOver/mm39ToMm10.over.chain.gz
```

`.gz` and `.bz2` chain files can be passed as-is; FastCrossMap decompresses them
on the fly.

Browse every assembly pair at
https://hgdownload.soe.ucsc.edu/downloads.html.

---

## Download a Reference Genome (VCF / GVCF / MAF only)

These three formats update the `REF` allele after the coordinate moves, so they
need the *target* assembly's FASTA:

```bash
# hg38
wget https://hgdownload.soe.ucsc.edu/goldenPath/hg38/bigZips/hg38.fa.gz
gunzip hg38.fa.gz
samtools faidx hg38.fa         # optional, but recommended
```

The FASTA is read by random access, so a 3 GB genome does not cost 3 GB of RAM.

---

## Verify the Installation

The repository ships a per-format toy dataset with committed expected output, so
you can confirm a build is correct with `diff` rather than by eye — see
[Quick Start](QuickStart).

---

## Next Steps

- [Quick Start](QuickStart) — install, verify, and run one conversion per format
- [Advanced Usage](Advanced) — full CLI reference and performance tuning
