# Many independent GPU cases on NERSC Perlmutter

Most production work in our codes is many independent single-device runs (parameter scans, resolution ladders,
optimisation restarts), not one large run. The aim is throughput: one case per A100, four per node, every GPU busy.

## One case per GPU, one job step per case

Run each case as its own one-task, one-GPU `srun` step inside a batch job, in the background, with a final `wait`. A
crash then costs one case, not the job. Steps that share a node need `--exact`, so that each step takes only what it
asks for, and an explicit share of the CPUs and memory; without them the first step claims the whole node and the
others wait.

Request the GPU of each step with `--gpus=1`. In a job allocated with `--gpus-per-node=4`, steps launched with
`--gpus-per-task=1`, `--gres=gpu:1` or `--mem-per-gpu` waited for each other (`step creation temporarily disabled`
in the job log), so a 4-GPU node ran one case at a time without any error. NERSC's own example of parallel
single-GPU steps uses `--gpus-per-task 1` with `--ntasks-per-node=4` on the job and `-c 1 --mem-per-cpu`; if you use
another form, check in the job log or with `sacct -j <job> -o JobID,Start,End` that the steps really overlap.
Measured with identical 1.05 M-cell cases (A100, float64): one GPU in the `shared` QOS did 21 cases per hour; a full
node with the serialised steps did 26 per hour, 6.5 per GPU, about 0.3 of the expected rate. With `--gpus=1`, cases on
different GPUs of a node ran in the same time as alone (1939 s and 1933 s for one case), so throughput is the number of
GPUs times the one-GPU rate.

```bash
gpus=${SLURM_GPUS_ON_NODE:-4}
srun -N1 -n1 -c 32 --gpus=1 --mem=$((220 / gpus))G --exact \
  python run_case.py "$args" > "logs/$name.log" 2>&1 &
# ... one such line per worker, then
wait
```

Do not launch `srun` probes inside a step, and do not size anything from `SLURM_NTASKS`: inside a step it is the
job's value, not the step's.

## Resubmittable case lists

Keep the cases in a text file, one per line. Let each GPU worker claim the next unclaimed line (an atomic `mkdir` of a
claim directory is enough), so long and short cases share the GPUs without idle time, and write a marker per finished
case that the next submission skips. A sweep that hits its time limit is then resumed by submitting the same list
again. Run one job per list at a time.

## Queues and limits

For one or two GPUs use the `shared` QOS: it is charged for the fraction of the node used (a quarter node-hour per
GPU-hour). Several concurrent one-GPU `shared` jobs are often the simplest way to run a list. Use `interactive` or
`shared_interactive` for short tests and debugging; they allow only two jobs per user (the `debug` QOS also two
running), shared with every other session you have open. A `regular` job with a short time limit backfills well.
Check the current limits on the NERSC queue-policy page before planning a large sweep.

Set `XLA_PYTHON_CLIENT_PREALLOCATE=false` for JAX codes, so that each process holds only what it uses and the reported
device memory is the real peak.
