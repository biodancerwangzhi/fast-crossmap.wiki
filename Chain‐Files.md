# Chain Files

Chain files define the coordinate mapping between different genome assemblies. They are required for all coordinate conversions.

## Where to Download

All chain files are available from UCSC Genome Browser:
https://hgdownload.cse.ucsc.edu/downloads.html

## Human Genome

### hg19 (GRCh37) Conversions

```bash
# hg19 → hg38
wget https://hgdownload.cse.ucsc.edu/goldenpath/hg19/liftOver/hg19ToHg38.over.chain.gz

# hg19 → hg18
wget https://hgdownload.cse.ucsc.edu/goldenpath/hg19/liftOver/hg19ToHg18.over.chain.gz
```

### hg38 (GRCh38) Conversions

```bash
# hg38 → hg19
wget https://hgdownload.cse.ucsc.edu/goldenpath/hg38/liftOver/hg38ToHg19.over.chain.gz

# hg38 → hg18
wget https://hgdownload.cse.ucsc.edu/goldenpath/hg38/liftOver/hg38ToHg18.over.chain.gz
```

## Mouse Genome

### mm9 Conversions

```bash
# mm9 → mm10
wget https://hgdownload.cse.ucsc.edu/goldenpath/mm9/liftOver/mm9ToMm10.over.chain.gz

# mm9 → mm39
wget https://hgdownload.cse.ucsc.edu/goldenpath/mm9/liftOver/mm9ToMm39.over.chain.gz
```

### mm10 Conversions

```bash
# mm10 → mm39
wget https://hgdownload.cse.ucsc.edu/goldenpath/mm10/liftOver/mm10ToMm39.over.chain.gz

# mm10 → mm9
wget https://hgdownload.cse.ucsc.edu/goldenpath/mm10/liftOver/mm10ToMm9.over.chain.gz
```

### mm39 Conversions

```bash
# mm39 → mm10
wget https://hgdownload.cse.ucsc.edu/goldenpath/mm39/liftOver/mm39ToMm10.over.chain.gz
```

## Other Species

Browse all available chain files:
https://hgdownload.cse.ucsc.edu/downloads.html

Common species include:
- Rat (rn6, rn7)
- Zebrafish (danRer10, danRer11)
- Drosophila (dm6)
- C. elegans (ce11)
- Yeast (sacCer3)

## Chain File Format

Chain files are tab-delimited text files that can be compressed (.gz or .bz2).

FastCrossMap supports:
- Uncompressed chain files
- Gzip compressed (.gz)
- Bzip2 compressed (.bz2)

## Storage Recommendations

Chain files are typically 50-200 MB compressed. Store them in a central location:

```bash
# Create chain directory
mkdir -p ~/genomes/chains

# Download commonly used chains
cd ~/genomes/chains
wget https://hgdownload.cse.ucsc.edu/goldenpath/hg19/liftOver/hg19ToHg38.over.chain.gz
wget https://hgdownload.cse.ucsc.edu/goldenpath/hg38/liftOver/hg38ToHg19.over.chain.gz
```

## Next Steps

- [Quick Start Guide](Quick-Start)
- [BED Format Usage](Usage-BED)
