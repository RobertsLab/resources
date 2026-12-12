# Roberts Lab Computing

Using computers is an integral part of Roberts Lab activities. The majority of our projects take on some form of bioinformatics analysis and manipulation of large data sets. Although we don't perform any high level programming, you will need to become familiar with basic command line syntax.

Below is a list of computing resources we have available, as well as some links to help you begin learning.

---

## Server Status

<table data-status-base="https://raw.githubusercontent.com/RobertsLab/resources/server-status/status">
  <thead>
    <tr><th>Server</th><th>Status</th><th>Last checked</th><th>Daily health</th></tr>
  </thead>
  <tbody>
    <tr data-host="raven">
      <td><code>raven.fish.washington.edu</code></td>
      <td class="ss-state"><span class="ss-dot ss-unknown"></span><span class="ss-label">checking…</span></td>
      <td class="ss-time">—</td>
      <td><a href="#raven-disk-cpu">disk / CPU below</a></td>
    </tr>
    <tr data-host="gannet">
      <td><code>gannet.fish.washington.edu</code></td>
      <td class="ss-state"><span class="ss-dot ss-unknown"></span><span class="ss-label">checking…</span></td>
      <td class="ss-time">—</td>
      <td class="ss-health" data-health="gannet" data-dashboard="../Gannet-Dashboard/">loading…</td>
    </tr>
    <tr data-host="klone">
      <td><code>klone.hyak.uw.edu</code></td>
      <td class="ss-state"><span class="ss-dot ss-unknown"></span><span class="ss-label">checking…</span></td>
      <td class="ss-time">—</td>
      <td><a href="#klone-allocation">allocation below</a></td>
    </tr>
  </tbody>
</table>

Checks run automatically — the timestamp shows when each host was last reached. Hover a status for details. A reading older than 90 minutes is shown as `unknown` rather than as a stale green light.

!!! note
    A green light only means the machine answered on the network. It does not mean Slurm is healthy, that there is free disk space, or that your jobs are running. For Hyak-wide outages and maintenance, check [UW-IT service status](https://it.uw.edu/help/servicestatus/) and the [Hyak blog](https://hyak.uw.edu/blog/) for scheduled maintenance.

### Raven Disk / CPU

<p class="ss-raven-meta">Loading raven's latest snapshot…</p>

<table data-raven-stats-base="https://raw.githubusercontent.com/RobertsLab/resources/server-status/status">
  <thead>
    <tr><th>Mount</th><th>Size</th><th>Used</th><th>Available</th><th>% Full</th></tr>
  </thead>
  <tbody class="ss-raven-disks">
    <tr><td colspan="5">Loading…</td></tr>
  </tbody>
</table>

<div data-raven-history data-status-base="https://raw.githubusercontent.com/RobertsLab/resources/server-status/status"></div>

This comes from a [daily snapshot](https://gannet.fish.washington.edu/v1_web/owlshell/bu-github/ghr.log) (`df` plus CPU load) that raven writes to gannet each morning around 7am, not from the live network check above — so it can be up to a day old, and it is flagged if the snapshot itself goes stale. Drives are listed fullest first. Open **Usage history** below the table for CPU and memory over time and who is using raven (the top 5 accounts by CPU, the **Winners** list, each day). Raven keeps only its latest snapshot, so that history is collected by the status probers one day at a time.

### Gannet Health

<div data-gannet-summary data-status-base="https://raw.githubusercontent.com/RobertsLab/resources/server-status/status">
  <p>Loading gannet's latest health report…</p>
</div>

Gannet writes a [daily health report](https://gannet.fish.washington.edu/v1_web/owlshell/latest.txt) covering disk and inode use, memory, RAID, services, and kernel errors. See the **[Gannet Dashboard](Gannet-Dashboard.md)** for the full report and day-by-day history.

### Klone Allocation

<div data-hyak-alloc data-status-base="https://raw.githubusercontent.com/RobertsLab/resources/server-status/status">
  <p>Loading klone's latest hyakalloc snapshot…</p>
</div>

This is the output of [`hyakalloc`](https://gannet.fish.washington.edu/v1_web/owlshell/hyakalloc.txt), run on klone at 6am each day and picked up here by about 8am. Each row is a partition we can submit to with `--account` / `--partition`; the bars show how much of it lab and CoEnv jobs were using at that moment. Partitions at 90%+ in use are marked critical, 75%+ as warnings. **Checkpoint idle** is the number of idle CPUs and GPUs on the `ckpt` partition across Hyak, available to preemptible jobs. Open **Usage history** under the table for day-by-day CPU and memory use per partition over the last 30 days, built from the dated `hyakalloc_YYYY-MM-DD.txt` copies. For Hyak-wide outages, check [UW-IT status](https://status.uw.edu/).

## Accounts

You will need accounts with the following services in order to minimally function in the Roberts Lab:

- [GitHub](https://github.com): Needed for posting/responding to [RobertsLab/resources Issues](https://github.com/RobertsLab/resources/issues)

- [Slack](https://slack.com): Needed for participation in the [Roberts Lab Slack channels](https://genefish.slack.com)

## Computers
You're free to use your own computer for any computing task that you wish. However, some of the computing work that you will perform will require lengthy run times. As such, we have computers available for you to use. Plus, Roberts Lab computers have better processors and much more RAM, which will allow you to keep your computer free for doing fun stuff, like reading Facebook (or scientific papers).

### Local Computers

Here is a table of computers we have in the lab that are available for use. **Raven is the lab's main shared computer** and the one most people use day to day, for interactive analysis and [RStudio Server](raven_RStudio-Server.md) (see also [Conda on Raven](raven_Conda.md)). The other machines are mostly tied to instruments or specific uses, listed under Primary Use.

| Name        | Operating System                       | Location | CPU Cores                       | Memory          | Storage               | Primary Use                              | External Drives |
|-------------|----------------------------------------|----------|---------------------------------|-----------------|-----------------------|------------------------------------------|-----------------|
| genefish    | macOS Sierra (10.12), Windows 7        | 230      | 2.3 GHz Intel Core i7 Quad Core | 16GB            | 1TB                   |                                          |                 |
|             | Windows 7 Enterprise (64-bit)          | 228      |                                 |                 |                       | qPCR                                     |                 |
| woodpecker  | Windows 7 Enterprise (64-bit)          | 209      | 16                              | 64GB            | 2TB                   | Bioanalyzer;NanoDrop;NanoPore;proteomics |                 |
| swoose      | Ubuntu 16.04.1/Windows 10 Pro (64-bit) | 209      | 24                              | 72GB            | 1.5TB                 | Sam                                      | 8TB             |
| swan        | Windows 7 Enterprise (64-bit)          | Brinnon  | 24                              | 72GB            | 500GB                 | titrator                                 |                 |
| raven       | Ubuntu (18.04LTS)                      | 213      | 48                              | 256GB           | 1TB                   | Main shared lab computer; RStudio Server | 2 x 1TB         |


A more detailed spreadsheet, including IP addresses is below (Google Sheet). You'll need to request access from Steven or Sam.

- [Roberts Lab Computers](https://docs.google.com/spreadsheets/d/1mtIITcjqZVEQtynYZFdOdx51uXTiXP7Jvvzv_SnWCDY/edit?usp=sharing)

### Remote Computers

The following are "nodes" or "slices" which we have within the Univ. of Washington's High Performance Computing (HPC) cluster, called "Hyak." The current subset we're a part of is called "Klone." See [the Klone Handbook section on "Adding a User"](https://robertslab.github.io/resources/klone_Adding-a-User/) to request access.

NOTE: All users have access to the checkpoint partition (`ckpt`), but run times are limited to 5hrs and are subject to availability, as the pool of slices in the checkpoint partition are simply idle slices owned by other people.

| ACCOUNT | PARTITION | CPUS | MEMORY | GPUS | STATUS |
|---|---|---|---|---|---|
| coenv | compute | 40 | 188G | 0 | TOTAL |
| coenv | cpu-g2 | 928 | 7305G | 0 | TOTAL |
| srlab | cpu-g2-mem2x | 32 | 503G | 0 | TOTAL |


!!! important
    The `coenv` `cpu-g2` is a set of shared resources. We have dedicated access to 32CPUs and 500GB of RAM.
    If interested in using more than our allocation, you will need to reach out to other PIs to see if you can use some of their allocations.

    #### cpu-g2 (mem2x) Shared Resource Contributions

    | Account                         | CPUs | Memory |
    |-----------------------------|------|--------|
    | uwit-cpu-g2-mem2x           | 32   | 490G   |
    | nrdg-cpu-g2-mem2x           | 32   | 490G   |
    | psych-cpu-g2-mem2x          | 32   | 490G   |
    | rheum-cpu-g2-mem2x          | 32   | 490G   |
    | stf-cpu-g2-mem2x            | 192  | 3010G  |
    | vsm-cpu-g2-mem2x            | 192  | 3010G  |
    | comdata-cpu-g2-mem2x        | 32   | 490G   |
    | stergachislab-cpu-g2-mem2x  | 192  | 3010G  |
    | radlab-cpu-g2-mem2x         | 32   | 490G   |
    | carrolllab-cpu-g2-mem2x     | 32   | 490G   |
    | uwb-cpu-g2-mem2x            | 64   | 994G   |
    | srlab-cpu-g2-mem2x          | 32   | 490G   |
    | kawaldorflab-cpu-g2-mem2x   | 32   | 490G   |
    | astro-cpu-g2-mem2x          | 64   | 994G   |
    | escience-cpu-g2-mem2x       | 32   | 490G   |

**Checkpoint Resources — Idle**

| | CPUS | GPUS |
|---|---|---|
| Idle | 8750 | 205 |





## Printers
You can send print jobs wirelessly to the Brother HL-L2395DW395DW printer in rm 209.

Windows computers:

1. Download the [printer driver software](https://support.brother.com/g/b/downloadtop.aspx?c=us&lang=en&prod=hll2395dw_us_as) to your computer.

2. Add the printer via: Settings-> Devices -> Printers and Scanners. You'll need to enter the IP address of the printer which is listed on the [Roberts Lab Computers spreadsheet](https://docs.google.com/spreadsheets/d/1mtIITcjqZVEQtynYZFdOdx51uXTiXP7Jvvzv_SnWCDY/edit#gid=0).

For Macs:

1. Add the printer via: System preferences-> Printers and scanners. You'll need to enter the IP address of the printer which is listed on the [Roberts Lab Computers spreadsheet](https://docs.google.com/spreadsheets/d/1mtIITcjqZVEQtynYZFdOdx51uXTiXP7Jvvzv_SnWCDY/edit#gid=0).

  - You may need to change the 'Use' drop down menu:

    - Choose 'select software'

    - Select 'Brother HL-L2395DW CUPS'.

  - You will need to change the *Protocol* to 'HP Jetdirect-Socket'.

## Software

To limit clutter on this page, we've assembled a list of software currently installed on each lab computer:

- [Lab Software](Lab-Software.md)

If you need/want any particular software installed that isn't on the list, please submit a [GitHub Issue](https://github.com/RobertsLab/resources/issues). Please consider that we prefer to use free, open-source software.

## Reproducibility

Reproducibility is of the utmost importance to your, and the Roberts Lab, success! This means that someone (ironically, usually yourself) should be able to look at your notebook and get the same results you did by executing the same commands with the same files you used.

Our standard approach is to do analyses in [Quarto](https://quarto.org/) (`.qmd`) or R Markdown (`.Rmd`) documents in a GitHub repository. These keep code (R, bash, or Python chunks), output, and narrative together, so anyone can re-run the document top to bottom. Capture the software environment too (a container, `environment.yml`, or `renv.lock`). See [Computing Best Practices](Computing-Best-Practices.md) and [Data Management](Data-Management.md).



## Learning & Other Resources

### Data Management, Reproducibility, and Collaboration

Please be sure to read the article linked below. It is a great starting point on understanding how to properly manage and manipulate data.

- [Good Enough Practices in Scientific Computing (Wilson et al, 2017)](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005510)

### Learning the Basics

If you are new to using the command line (and/or other languages like R and Python), don't worry! We all were (and still are), so we know how you feel! The links below are lessons that take you through the basics - no prior experience needed!

- [Roberts Lab Bash Tutorial](../bash-tutorial.html) and [Git & GitHub Tutorial](../github-tutorial.html) (self-paced, start here)

- [Software Carpentry Introduction to The Shell (command line)](http://swcarpentry.github.io/shell-novice)

- [Software Carpentry Introduction to Python](http://swcarpentry.github.io/python-novice-inflammation)

- [Software Carpentry Introduction to R](http://swcarpentry.github.io/r-novice-inflammation)
