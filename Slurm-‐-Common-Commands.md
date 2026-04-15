Check job queue:

```shell
squeue -o "%.18i %.9P %.8j %.8u %.2t %.10l %.10M %.10V %.10S %.10e %.6D %.4C %.10m  %.10f %.10b %R"  -u $USER

squeue -o "%.18i %.9P %.8j %.8u %.2t %.10l %.10M %.10V %.10S %.10e %.6D %.4C %.10m  %.10f %.10b %R" -t RUNNING

squeue -o "%.18i %.9P %.8j %.8u %.2t %.10l %.10M %.10V %.10S %.10e %.6D %.4C %.10m  %.10f %.10b %R" -t PENDING

squeue -o "%.18i %.9P %.8j %.8u %.2t %.10l %.10M %.10V %.10S %.10e %.6D %.4C %.10m  %.10f %.10b %R" -t RUNNING -w 2402-gpu-node0047
```

Check node status:

```shell
sinfo -eO "NodeList:50,CPUs:8,Memory:9,Gres:14,Features:20,NodeAIOT:16"

sinfo -eO "NodeList:50,Partition:10,CPUs:8,Memory:9,Gres:14,Features:20,NodeAIOT:16"

sinfo -eO NodeList:50,Partition:10,CPUs:8,Memory:9,Gres:14,Features:20,NodeAIOT:16 | awk 'NR==1 || ($0 ~ /gpu/)'

sinfo -eO NodeList:50,Partition:10,CPUs:8,Memory:9,Gres:14,Features:20,NodeAIOT:16 | awk 'NR==1 || ($0 ~ /gpu/ && $0 ~ /5sigma/)'
```

Get an interactive shell with resources:

For the meaning of each flag, please check https://github.com/xk-huang/wiki/wiki/Slurm-%E2%80%90-CU-Insomnia#submitting-jobs

```shell
srun --pty -t 0-01:00 -c 10 --mem=40gb  -C mem512 -A 5sigma bash -i

srun --pty -t 0-01:00 -c 10 --mem=40gb --gres=gpu:2 -C l40 -A 5sigma bash -i
```

To enter an existing job:

```shell
JOB_ID=
srun --pty --overlap --jobid $JOB_ID bash
```

You can get `JOB_ID` with `squeue -u $USER`.


## Problem: H100 is shared with between 5sigma & rcs1

```shell
sinfo -eO NodeList:50,Partition:10,CPUs:8,Memory:9,Gres:14,Features:20,NodeAIOT:16 | awk 'NR==1 || ($0 ~ /0050/ && $0 ~ /gpu/)'
```
