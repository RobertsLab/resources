# Bioinformatics Basics

The core skills and first steps shared by nearly every sequencing project in the lab. Work through this page before moving on to a specific workflow ([Gene Expression](bio-Gene-expression.md), [DNA Methylation](bio_DNA-methylation.md), [Transcriptome Assembly](bio_Transcriptome-assembly.md), or [Annotation](bio-Annotation.md)).

## 1. Where to work

- **Your project repository**: every analysis lives in a GitHub repo under [RobertsLab](https://github.com/RobertsLab), organized as in [Computing Best Practices](Computing-Best-Practices.md) (`code/`, `data/`, `outputs/`, each with a `README.md`).
- **Quarto or R Markdown documents** in `code/`, numbered in the order they run (e.g. `01-fastqc.qmd`, `02-trimming.qmd`). Bash commands go in `bash` chunks, so the commands and their output are documented together.
- **Compute**: small jobs and interactive work on Raven ([RStudio Server](raven_RStudio-Server.md)); anything large on Klone ([Quick Start](klone_quick-start.md), [Running a Job](klone_Running-a-Job.md)). Use the lab's [containers](klone_containers.md) or a [conda environment](raven_Conda.md) so your software versions are recorded.
- **Data**: raw reads stay on Owl (`nightingales`) and are never edited. Large outputs go to Gannet, not GitHub. See [Data Management](Data-Management.md) and [File Transfers](klone_File-Transfers.md).

## 2. The shell

Almost every bioinformatics tool is run from the command line.

- [**Roberts Lab Bash Tutorial**](../bash-tutorial.html): a self-paced, hands-on walkthrough of the Unix shell (navigating the file system, creating files, wildcards, redirection, and pipes). Start here if the command line is new to you.
- [Introducing the Shell](http://swcarpentry.github.io/shell-novice/01-intro/) (Software Carpentry)
- [Introduction to the Command Line for Genomics](https://datacarpentry.org/shell-genomics/) (Data Carpentry)

Commands worth knowing well for sequence files: `head`, `less`, `wc -l`, `grep`, `cut`, `sort`, `uniq`, `zcat` (for `.gz` files), and loops (`for file in *.fastq.gz; do ...; done`).

## 3. Know your file formats

| Format | What it holds | Quick look |
|---|---|---|
| FASTA (`.fa`, `.fasta`) | Sequences (genomes, transcripts, proteins) | `grep -c ">" file.fasta` counts sequences |
| FASTQ (`.fastq.gz`) | Sequencing reads with per-base quality scores; 4 lines per read | `echo $(( $(zcat file.fastq.gz | wc -l) / 4 ))` counts reads |
| GFF/GTF (`.gff3`, `.gtf`) | Genome feature annotations (genes, exons) | `cut -f3 file.gff3 | sort | uniq -c` counts feature types |
| SAM/BAM (`.sam`, `.bam`) | Reads aligned to a reference | `samtools flagstat file.bam` summarizes alignments |
| BED (`.bed`) | Genomic intervals | `head file.bed` |

Lab genomes, transcriptomes, and annotation files are listed in [Genomic Resources](Genomic-Resources.md).

## 4. First steps with new sequencing data

These steps are the same at the start of most projects.

1. **Verify the download.** Compare MD5 checksums against those from the sequencing facility before doing anything else (see [File Transfers](klone_File-Transfers.md#verifying-transfers-with-checksums) and the NGS plan in [Data Management](Data-Management.md)).
2. **Check read quality** with [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) on every file, then combine the reports with [MultiQC](https://multiqc.info/) so you can compare samples side by side. Look for low-quality samples, adapter content, and outliers.

    ```bash
    fastqc --threads 8 --outdir ../outputs/01-fastqc/ ../data/raw/*.fastq.gz
    multiqc ../outputs/01-fastqc/ --outdir ../outputs/01-fastqc/
    ```

3. **Trim if needed** (adapters and low-quality bases), for example with [fastp](https://github.com/OpenGene/fastp), then re-run FastQC/MultiQC on the trimmed reads to confirm the result. Whether trimming is necessary depends on the downstream tool; see the workflow pages.
4. **Record what you did** in your Quarto document and lab notebook: tool versions, parameters, and a short interpretation of the QC results.

From here, move on to the workflow for your data type: [Gene Expression](bio-Gene-expression.md), [DNA Methylation](bio_DNA-methylation.md), or [Transcriptome Assembly](bio_Transcriptome-assembly.md).

## 5. Sequence similarity: BLAST

BLAST is one of the most common tasks in the lab, used for annotation and for identifying unknown sequences. Shared BLAST databases are on Raven in `/home/shared/blast_dbs` (see [Lab Software](Lab-Software.md)); for annotation workflows built on BLAST, see [Annotation](bio-Annotation.md) and the [TUSK BLAST module](https://robertslab.github.io/tusk/modules/04-blast.html).

## 6. Video walkthroughs

Recorded tutorials from FISH546. Some details (tool versions, servers, and Jupyter rather than Quarto) are dated, but the concepts still apply.

**BLAST: starting from a FASTA and downloading BLAST**

<iframe width="560" height="315" src="https://www.youtube.com/embed/i2RcnuT5DRY?start=605" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

**Running FastQC**

<iframe width="560" height="315" src="https://www.youtube.com/embed/5LYnq84Pjzk" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
