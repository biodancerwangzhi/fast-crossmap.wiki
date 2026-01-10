# Installation Guide

This guide covers all methods to install FastCrossMap on different platforms.

## System Requirements

- **Operating System**: Linux, macOS, or Windows
- **Memory**: Minimum 512 MB RAM (recommended 2 GB+)
- **Disk Space**: ~10 MB for binary, additional space for chain files

**Note**: Windows builds do not include BAM/SAM/CRAM support due to htslib dependencies. For BAM processing, use Linux or macOS.

---

## Method 1: Pre-built Binaries (Recommended)

Download pre-compiled binaries from the [Releases page](https://github.com/biodancerwangzhi/fast-crossmap/releases).

### Linux (x86_64)

```bash
# Download
wget https://github.com/biodancerwangzhi/fast-crossmap/releases/latest/download/fast-crossmap-linux-x64.tar.gz

# Extract
tar -xzf fast-crossmap-linux-x64.tar.gz

# Make executable
chmod +x fast-crossmap

# Test
./fast-crossmap --version

# Optional: Move to PATH
sudo mv fast-crossmap /usr/local/bin/
```

### macOS (Apple Silicon)

```bash
wget https://github.com/biodancerwangzhi/fast-crossmap/releases/latest/download/fast-crossmap-macos-arm64.tar.gz
tar -xzf fast-crossmap-macos-arm64.tar.gz
chmod +x fast-crossmap
./fast-crossmap --version
```

### Windows (x86_64)

**Note**: Windows builds do not support BAM/SAM/CRAM format.

1. Download `fast-crossmap-windows-x64.zip` from [Releases](https://github.com/biodancerwangzhi/fast-crossmap/releases)
2. Extract the ZIP file
3. Run: `fast-crossmap.exe --version`

---

## Method 2: Build from Source

### Prerequisites

- **Rust**: Version 1.70 or later
- **Git**: For cloning the repository

### Install Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
```

### Build FastCrossMap

```bash
git clone https://github.com/biodancerwangzhi/fast-crossmap.git
cd fast-crossmap
cargo build --release
./target/release/fast-crossmap --version
```

---

## Verify Installation

```bash
fast-crossmap --version
fast-crossmap --help
```

---

## Next Steps

- [Quick Start Guide](Quick-Start) - Get started in 5 minutes
- [Download Chain Files](Chain-Files) - Get coordinate conversion files
