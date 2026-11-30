---
title: "AI and Simulation Lab Usage"
layout: "lab-page"
toc: false
draft: false
---

Before submitting jobs to the AI and Simulation Laboratory (ASL), read the [ASL Slurm User Guide 2026](https://asl.ait.ac.th/slurm-guide-2026.html).

## Submit several jobs and run one at a time

You can submit several jobs, and Slurm runs at most one per person at a time. Your other jobs stay queued without consuming compute resources. They become eligible to start automatically when your running job ends, once any dependencies are met and resources are available. `AssocMaxJobsLimit` means you have reached your running-job limit. `Dependency` means the job is waiting for a prerequisite.

## Fair share determines queue priority

Recent GPU use lowers your priority, so someone who submits later but has used less GPU time may run first. The effect of past usage halves every seven days. Time spent waiting and job size also affect priority.

| Command | What it tells you |
| --- | --- |
| `squeue --me` | `Priority` means higher-priority jobs are ahead. `Resources` means your job is waiting for the resources it requested to become available. |
| `sprio -u $USER` | Shows the priority points for your queued jobs. |
| `myshare` | Shows your fair-share score and place in line. |

## Request the GPUs you need

Jobs that request more GPUs may wait longer because all requested GPUs must be available at once. If your job fits within **24 GB of GPU memory per GPU**, submit with `-p ASL-gpu,ASL-solar,ASL-lunar` to let Slurm use any of those partitions. Requesting fewer GPUs when your workload allows can also shorten the wait.
