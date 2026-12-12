# Transferring Files to and from Klone

This page covers moving data between your computer, Klone (UW Hyak), and the lab storage servers (Gannet and Owl). For where files should live on Klone, see [Data Storage and System Organization](klone_Data-Storage-and-System-Organization.md).

!!! tip "Which tool should I use?"
    - **`rsync`**: the lab's recommended tool for almost everything, from single files to whole directories. It can resume interrupted transfers and skips files that are already up to date.
    - **`scp`**: fine for a quick one-off copy of a small file.
    - **Globus**: for very large transfers (many hundreds of GB or more) or transfers from outside collaborators and sequencing facilities. See [Globus](#globus) below.

Replace everything in `<angle brackets>` (including the brackets) with your own values. All commands below are run **on your own computer** unless noted otherwise. Off campus, you may need the [Husky OnNet VPN](https://uwconnect.uw.edu/it?id=kb_article_view&sysparm_article=KB0034243) to reach Gannet and Owl.

## `rsync`

`rsync` copies files and directories from one location to another. It checks each file it transfers, and because it only sends what has changed, you can re-run the same command to resume a transfer that was interrupted. This matters for the large files we work with.

The options used throughout this page:

- `--archive` (`-a`): copy directories recursively and keep timestamps and permissions
- `--verbose` (`-v`): list each file as it is copied
- `--progress` (`-P` also adds resuming of partial files): show transfer progress

### Copy a file to Klone

```bash
rsync --archive --progress --verbose /path/on/your/computer/file.txt <UW_NetID>@klone.hyak.uw.edu:/gscratch/scrubbed/<UW_NetID>/directory/
```

### Copy a directory to Klone

The **trailing slash on the source** controls what gets copied:

```bash
# Copies the directory itself: creates .../<UW_NetID>/my-project on Klone
rsync --archive --progress --verbose /path/to/my-project <UW_NetID>@klone.hyak.uw.edu:/gscratch/scrubbed/<UW_NetID>/

# Copies only the directory's contents into the destination directory
rsync --archive --progress --verbose /path/to/my-project/ <UW_NetID>@klone.hyak.uw.edu:/gscratch/scrubbed/<UW_NetID>/my-project/
```

If you are unsure, add `--dry-run` to see what would be copied without copying anything.

### Copy files from Klone

```bash
rsync --archive --progress --verbose <UW_NetID>@klone.hyak.uw.edu:/gscratch/scrubbed/<UW_NetID>/file.txt /path/to/local/directory/
```

### Copy only some files

Use `--include`/`--exclude` patterns, for example to pull back only the outputs you need and skip large intermediate files:

```bash
rsync --archive --progress --verbose \
  --include='*/' --include='*.html' --include='*.csv' --exclude='*' \
  <UW_NetID>@klone.hyak.uw.edu:/gscratch/scrubbed/<UW_NetID>/my-analysis/ ./my-analysis/
```

## Moving data between Klone and Gannet or Owl

Raw sequencing data lives on Owl (`/volume1/web/nightingales/`) and your working and output files belong in your Gannet folder (`/volume2/web/<your_folder>`); see [Data Management](Data-Management.md). The commands below are run **on a Klone login node** to pull data in or push results back. You need an account on Owl or Gannet (ask Sam or Steven); if a connection is refused, [open a GitHub Issue](https://github.com/RobertsLab/resources/issues) and Sam can check your settings.

Pull raw reads from Owl to Klone:

```bash
# Run on Klone
rsync --archive --progress --verbose <owl_username>@owl.fish.washington.edu:/volume1/web/nightingales/<species_directory>/*.fastq.gz /gscratch/scrubbed/<UW_NetID>/raw-reads/
```

Push results from Klone to your Gannet folder:

```bash
# Run on Klone
rsync --archive --progress --verbose /gscratch/scrubbed/<UW_NetID>/my-analysis/ <gannet_username>@gannet.fish.washington.edu:/volume2/web/<your_folder>/my-analysis/
```

Raw data in `nightingales` is also served over the web, so for a few files you can download directly on Klone, e.g. `wget https://owl.fish.washington.edu/nightingales/<species_directory>/<file>.fastq.gz`.

!!! warning "Remember to move results off scrubbed"
    Files in `/gscratch/scrubbed/` are deleted after a period without access. Copy anything you need to keep to Gannet (and commit code and small outputs to GitHub) when an analysis is done.

## Verifying transfers with checksums

For raw data and anything you will delete from its original location, compare MD5 checksums on both ends:

```bash
# On the source machine
md5sum *.fastq.gz > checksums.md5

# Copy checksums.md5 along with the files, then on the destination:
md5sum --check checksums.md5
```

Every file should report `OK`. (On macOS, use `md5 -r` instead of `md5sum` to generate checksums.) See the NGS section of [Data Management](Data-Management.md) for how the lab records checksums for sequencing data.

## `scp`

For a single small file, `scp` works too:

```bash
scp /path/on/your/computer/file.txt <UW_NetID>@klone.hyak.uw.edu:/gscratch/scrubbed/<UW_NetID>/
```

Unlike `rsync`, `scp` cannot resume an interrupted transfer, so use `rsync` for anything large.

## Globus

[Globus](https://www.globus.org/) is a web-based service for large, reliable transfers, and is often how sequencing facilities and collaborators share data. Log in at [app.globus.org](https://app.globus.org/) with your UW NetID. For how to reach Klone storage through Globus, follow the current [Hyak documentation](https://hyak.uw.edu/docs/), since setup details change. The older Mox-era setup using Globus Connect Personal is in [Code Snippets](code_Snippets.md#transfer-files-tofrom-mox-using-globus-connect-personal) for reference.

## Tips

- **Run long transfers inside `tmux` or `screen`** so they keep going if your connection drops, and re-run the same `rsync` command to resume if it stops.
- **Transfer a few large files, not many tiny ones.** Bundle directories of many small files first (`tar -czf results.tar.gz results/`).
- **Don't put large data files in Git.** Store them on Gannet or Owl and link to them from your repo.
- If a transfer fails with a permissions or login error, [open a GitHub Issue](https://github.com/RobertsLab/resources/issues) with the command you ran and the full error message.
