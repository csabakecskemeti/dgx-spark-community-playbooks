# Queue a batch on one shared Spark

Suppose a colleague is using your Spark and you have two experiments to run overnight. This playbook starts each experiment when the GPU becomes available, keeps them in the order you specify, and stops on the first failed command.

You need a Linux GB10 host with a working NVIDIA driver, `nvidia-smi`, Git, Bash and Python 3.8+ with `venv` support. Run on the host so the driver can see other users' processes. Check that your site's login policy permits unattended user processes after logout.

## 1. Inspect the GPU

On our occupied GB10, utilization read 0% while a resident compute process reported 44,378 MiB. Both GB10s we checked reported unavailable device-wide framebuffer memory. Check activity and resident processes before deciding to start work.

```sh
nvidia-smi
git clone https://github.com/genomics-dot/aftergpu.git
cd aftergpu
git checkout --detach 881753882adce9ce340b90f804cf25d5f709cc44
python3 -m venv .venv
. .venv/bin/activate
python -m pip install --no-index https://github.com/genomics-dot/aftergpu/releases/download/v0.2.0/aftergpu-0.2.0-py3-none-any.whl
aftergpu status --json
```

Look at `reasons`. A resident process makes the device ineligible. An empty list is a single available sample. The launcher checks again over ten quiet seconds and reserves the device before starting a job. Other launchers using AfterGPU on the same host network namespace honor that reservation.

## 2. Submit two short jobs and disconnect

This example runs the same 1 MiB CUDA round-trip twice so you can recognize each successful handoff in the log. Replace the two paths with your training and evaluation scripts when you're ready. Keep each script's GPU work in the foreground.

```sh
batch_dir=$(mktemp -d)
printf '%s\n' 'python3 examples/cuda_smoke.py' >"$batch_dir/first.sh"
printf '%s\n' 'python3 examples/cuda_smoke.py' >"$batch_dir/second.sh"
nohup sh examples/run-batch.sh "$batch_dir/first.sh" "$batch_dir/second.sh" \
    >"$batch_dir/batch.log" 2>&1 </dev/null &
echo "Batch PID $!"
echo "Read the log at $batch_dir/batch.log"
```

Save the printed path before you disconnect. Reconnect and run `tail -f` on that path. Each successful job produces a `CUDA round-trip OK 1048576 bytes` line followed by its `Finished` line. Once a job releases the device, the next job waits for its own quiet interval.

## Troubleshooting

- **The job keeps waiting.** Run `aftergpu status` in another session. A resident model server may hold a CUDA context between requests. Coordinate with its owner or leave the batch waiting.
- **A script failed.** The log names the script and its exit code. Fix it and start a fresh batch beginning with that script. Keep the earlier log.
- **The machine rebooted.** This foreground batch ends on reboot. Read the log and check your application's outputs before resubmitting interrupted work.
- **Other users launch commands directly.** The reservation coordinates cooperating launchers. An independently launched CUDA program can still start between samples. Use the site's scheduler on a managed cluster.

## Tested configuration

On a GB10 with driver 580.159.03 and Python 3.12.3, two CUDA checks completed after the initiating SSH session disconnected. A third test job deliberately exited 37. The batch logged the failure and skipped the fourth job. Jobs in this batch run in submission order. Separate batches do not share a first-in, first-out queue. [Hardware results and reproduction commands](https://github.com/genomics-dot/aftergpu/blob/881753882adce9ce340b90f804cf25d5f709cc44/benchmarks/GB10.md)
