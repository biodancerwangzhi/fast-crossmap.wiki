# Quick Start Guide

Get started with FastCrossMap in 5 minutes!

## Step 1: Download a Chain File

```bash
# Human hg19 → hg38
wget https://hgdownload.cse.ucsc.edu/goldenpath/hg19/liftOver/hg19ToHg38.over.chain.gz
```

## Step 2: Convert Your File

### BED Format
```bash
fast-crossmap bed hg19ToHg38.over.chain.gz input.bed output.bed
```

### BAM Format
```bash
fast-crossmap bam hg19ToHg38.over.chain.gz input.bam output.bam
```

### VCF Format
```bash
fast-crossmap vcf hg19ToHg38.over.chain.gz input.vcf output.vcf
```

## Step 3: Use Multi-threading

```bash
# Use 4 threads
fast-crossmap bed -t 4 hg19ToHg38.over.chain.gz input.bed output.bed
```

## Output Files

FastCrossMap generates:
- **Main output**: Successfully converted records
- **`.unmap` file**: Records that couldn't be converted

## Next Steps

- [BED Format Guide](Usage-BED)
- [BAM Format Guide](Usage-BAM)
- [VCF Format Guide](Usage-VCF)
- [Multi-threading Guide](Multi-threading)
