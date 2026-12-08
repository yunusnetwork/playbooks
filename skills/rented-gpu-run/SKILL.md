---
name: rented-gpu-run
description: Train or run models on rented cloud GPUs (Runpod, Lambda, Vast) without wasting money or losing work. Use when a job needs a GPU the local machine lacks, for fine-tuning, batch transcription, alignment or synthesis.
---

# Rented GPU runs that cannot run away

## Before creating anything

- Ask first. State the GPU, hourly price, expected hours and total.
- Prepare data locally (manifests, splits, held-out test set) so pod time is compute time.
- Choose the region where your network volume is; a volume cannot follow a pod to another data centre.
- Stage large inputs where the pod can fetch them fast (a private Hugging Face repo, object storage, the volume),
  not over a home connection. A 6 GB upload at 1 MB/s is two hours of a paid idle GPU.

## On the pod

- **Dead-man switch first.** `nohup bash -c 'sleep 14400; <terminate this pod via API>' & disown`. The API key is in the
  pod's environment (`/proc/1/environ` if the ssh session does not see it). Use the current API (old REST endpoints retire).
- **`wait $PIDS`, never a bare `wait`.** A bare `wait` also waits for the dead-man sleep, so the script never reaches its
  own shutdown line and the pod idles until the timer fires.
- **Never share the GPU** with a second job during training. An eval that OOM-kills the trainer costs more than waiting.
- **Checkpoint** every N steps to the volume, keep only the latest numbered one (disks fill: 5 GB checkpoints on a 70 GB
  volume) and make the trainer resumable (`--init <checkpoint>`, new data seed).
- Pin library versions that you tested; image defaults drift (a new torchaudio needing FFmpeg, torchvision breaking
  transformers imports).

## Watching

Monitor for silence, not only for "done": no new log line in N minutes, disk > 90%, ssh refused, pod gone. Check
the provider's pod list, not just your log.

## After

- Score on the held-out set with the same script as the baseline, in the same run, and write the numbers to a JSON.
- Keep a model only if it beats the working one on the metric that matters; otherwise record the result and delete it.
- Download what you keep, upload to private storage, delete the pod and any temporary volume. Report hours and cost.
