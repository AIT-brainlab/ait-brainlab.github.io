---
title: "AI and Simulation Lab Usage"
layout: "lab-page"
toc: false
draft: false
---

Before submitting jobs to the AI and Simulation Laboratory (ASL), read the [ASL Slurm User Guide 2026](https://asl.ait.ac.th/slurm-guide-2026.html).

## Submit several jobs and run one at a time

You can submit several jobs, but Slurm runs only one per person at a time. The rest wait in the queue and use no compute. When your running job ends, the next one starts automatically, as long as its dependencies are met and resources are free. `AssocMaxJobsLimit` means you have reached your running-job limit. `Dependency` means the job is waiting for a prerequisite.

## Fair share determines queue priority

Heavy recent GPU use lowers your priority. So someone who submits later but used less GPU time may run before you. The effect of past use halves every seven days. Waiting time and job size also matter.

| Command | What it tells you |
| --- | --- |
| `squeue --me` | `Priority` means higher-priority jobs are ahead. `Resources` means your job is waiting for the resources it requested to become available. |
| `sprio -u $USER` | Shows the priority points for your queued jobs. |
| `myshare` | Shows your fair-share score and place in line. |

## Request the GPUs you need

Jobs that ask for more GPUs may wait longer, because all the GPUs must be free at the same time. If your job fits within **24 GB of GPU memory per GPU**, submit with `-p ASL-gpu,ASL-solar,ASL-lunar` so Slurm can use any of those partitions. Asking for fewer GPUs, when your work allows it, also shortens the wait.
