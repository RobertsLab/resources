# Usage of Conda on Raven

Conda manages software and its dependencies in isolated environments. On Raven, a shared Anaconda installation is available to everyone; you do not need to install your own.

!!! tip "Consider a container first"
    For analyses you will also run on Klone, or that others need to reproduce exactly, a shared Apptainer container is often simpler than a conda environment. Shared lab containers on Raven are in `/home/shared/containers` (see [RStudio Server on Raven](raven_RStudio-Server.md) and [Klone containers](klone_containers.md)).

## Best Practices

- **One environment per project or analysis** to avoid dependency conflicts. Don't install packages into `base`.
- **Descriptive names**, such as `projectname_env` or `oyster-rnaseq`.
- **Pin versions** of the key tools you use in an analysis (e.g. `salmon=1.10.2`) so results can be reproduced.
- **Export your environment** to a file in your project repo (see below) so others, and future you, can rebuild it.
- **Prefer the `conda-forge` and `bioconda` channels** for bioinformatics software.

## Activating Conda

To activate the base (default) environment, run:

```bash
eval "$(/opt/anaconda/anaconda3/bin/conda shell.bash hook)"
```

This should change your shell prompt to look like this (it'll have your username instead of `sam`):

`(base) sam@raven:`

To avoid typing this every login, you can add the same line to the end of your `~/.bashrc`.

## Creating a New Environment

```bash
conda create -n myenv_name -c conda-forge -c bioconda package_name1 package_name2
```

For example, an environment for RNA-seq quantification with pinned versions:

```bash
conda create -n oyster-rnaseq -c conda-forge -c bioconda fastqc multiqc salmon=1.10.2
```

## Using an Environment

```bash
# Activate it
conda activate myenv_name

# Confirm which environment and tools you are using
conda env list
which salmon

# Leave it when you're done
conda deactivate
```

## Adding Packages Later

Activate the environment first, then install:

```bash
conda activate myenv_name
conda install -c conda-forge -c bioconda package_name
```

Install everything you need in as few commands as possible; adding packages one at a time makes conda's dependency solving slower and more likely to fail.

## Sharing and Reproducing an Environment

Export the environment to a YAML file and commit it to your project's GitHub repo (e.g. in `code/`):

```bash
conda env export --from-history -n myenv_name > environment.yml
```

`--from-history` lists only the packages you explicitly asked for, which keeps the file readable and lets it work across operating systems. Leave it off if you need an exact, fully pinned record of every package.

Anyone (including you on another machine, such as Klone) can then rebuild the environment:

```bash
conda env create -f environment.yml
```

## Cleaning Up

Environments can take a lot of disk space. Remove ones you no longer need, and clear cached package files:

```bash
conda env remove -n myenv_name
conda clean --all
```

## Getting Help

If something won't install or an environment breaks, [open a GitHub Issue](https://github.com/RobertsLab/resources/issues) with the commands you ran and the full error message.
