## tl;dr

Cluster name: Insomnia
Group name: 5sigma

No backup storage!

Please email hpc-support@columbia.edu for any inquiries on Insomnia.
Format:
- UNI:
- Name of the cluster: 
- Job ID:


## Document 
Insomnia
https://columbiauniversity.atlassian.net/wiki/spaces/rcs/pages/62145124/Insomnia+HPC+Cluster+User+Documentation


### Get Started

https://columbiauniversity.atlassian.net/wiki/spaces/rcs/pages/62145140/Insomnia+Getting+Started

Login
```shell
UID=
ssh $UID@insomnia.rcs.columbia.edu
ssh UID@som.rcs.columbia.edu
```
To setup ssh key (login without password): https://github.com/xk-huang/wiki/wiki/Setup-Env#prepare-account

Submit a job with the account name:
- Account: 5sigma	
- Full name: Biostatistics

srun
```shell
srun --pty -t 0-2:00 -A 5sigma bash -i
# Time format: D-HH:MM
```

sbatch
```shell
#!/bin/sh
#
# Simple "Hello World" submit script for Slurm.
#
# Replace ACCOUNT with your account name before submitting.
#
#SBATCH --account=ACCOUNT        # Replace ACCOUNT with your group account name
#SBATCH --job-name=HelloWorld    # The job name
#SBATCH -N 1                     # The number of nodes to request
#SBATCH -c 1                     # The number of cpu cores to use (up to 32 cores per server)
#SBATCH --time=0-0:30            # The time the job will take to run in D-HH:MM
#SBATCH --mem-per-cpu=5G         # The memory the job will use per cpu core
 
hostname;date;pwd
 
# End of script
```

### Submitting Jobs
https://columbiauniversity.atlassian.net/wiki/spaces/rcs/pages/62145134/Insomnia+-+Submitting+Jobs

Do not run jobs on **Login Nodes**!!!
Do not run jobs on **Login Nodes**!!!
Do not run jobs on **Login Nodes**!!!

#### Core-based jobs

use less than a full node

Cores
```shell
#SBATCH -c 1
# or
#SBATCH --cpus-per-task=1
```
Maximum number of cores: 32

Memory
```shell
#SBATCH --mem 100gb
# or
#SBATCH --mem-per-cpu 10gb
# `G` is the same to `gb`
```
It is specified for 1 node.
By default, it is 5,800 MB per CPU.

#### Node-based jobs

Use more than 1 node, typically with `mpi`.

Number of node
```shell
#SBATCH -N 1
# or
#SBATCH --nodes=1
```
Memory
```shell
#SBATCH --mem=510G
# `G` is the same to `gb`
```
Standard nodes have about 510G memory.

Add constraints to use specific type of node:
```
#SBATCH -C mem400
#SBATCH -C mem1024
#SBATCH --constraint=mem1024
```

#### Interactive jobs
```shell
srun --pty -t 0-01:00 -A <ACCOUNT> /bin/bash
```
Specify large memory node
```shell
srun --pty -t 0-01:00 -C mem1024 --mem 1024gb -A <ACCOUNT> /bin/bash
```

#### List of job directives (arguments)

https://columbiauniversity.atlassian.net/wiki/spaces/rcs/pages/62145134/Insomnia+-+Submitting+Jobs#Insomnia-SubmittingJobs-BasicJobDirectives

`--time; -t`: 
- maximum time is 5d
- Format: "m", "m:s", "h:m:s", "d-h", "d-h:m", "d-h:m:s".

`--cpus-per-task; -c`: 
- maximum cores are 24 per node

`--mem` and `--mem-per-cpu`:
- By default, it is  5,800 MB per CPU
- (As of Feb, 2024), 
	- 24 standard node with 512 GB memory
	- 5 high memory node with 1TB

`--exclusive`: this allocates nodes in in exclusive mode

#### Job Array (Related to `step_id`)

Submit multiply copies of a job:
```shell
sbatch -a 1-5 helloworld.sh
```
Use the env var in to job to access job id:
```shell
$SLURM_ARRAY_TASK_ID
```

Access the job by adding `_step_id` started from `1` to `5`:
```
scontrol show job 629249_1
```

Maximum number of job: 1,001 jobs

#### Job scheduling basics (time quota)

For node in your group, time is 5d;
For nodes from other group, it is 12h.

#### Job limits

For one user:

Maximum number of jobs running: 1,005 jobs
Maximum number of jobs submitted: 5,000 jobs.

Exceed the limit leads to **Job violates accounting/QOS policy** (job submit limit, user's size and/or time limits).

#### Slurm quick guide
https://slurm.schedmd.com/quickstart.html

### Software

Open an interactive job
```shell
srun --pty -t 2 -A 5sigma --gres --gres=gpu:1 bash
```

Check available modules:
```shell
module avail
```

There are other softwares like Mathematica, OpenMPI, VSCode Server
### Job Example

#### GPU

```shell
--gres=gpu:1
```

3 GPU nodes: `2402-gpu-node00[35-37]`

If we need to use `nvcc`
```shell
module load cuda
```

#### Apptainer

Also see [[240821- Computation Resrouce - UF]]


### Storage

Home: 50GB, at `/insomnia001/home/$UNI`.
The env var is `$HOME`.

Each group on Insomnia has >=1TB `scratch`
No backup.
`/insomnia001/depts/<ACCOUNT>`

The paths
```shell
/insomnia001/home/xh2689
/insomnia001/depts/5sigma/users/xh2689
```

#### Projects and Users

Shared projects: `cd /insomnia001/depts/msph/users/<UNI>`

User's files: `cd /insomnia001/depts/msph/projects/<PROJECT>`

#### Inodes

Inodes are used to store information for every files and directories.

The maximum number of inodes for home is 150,000
- If you use it up, ask the admins to increase.

Clean unused files of `conda`
```shell
# First test run
conda clean --all --dry-run

conda clean --all
```

### Technical Information (Specs)

40 nodes
- 24 512GB standard nodes
	- 2 CPUs, 40 cores per CPU
	- Usable cores: 160
	- Mem: 512GB
	- Network: HDR Infiniband
- 9 high memory nodes
	- Mem: 1TB
- 3 GPU nodes with 2 L40 GPU
- 2 GPU nodes with 2 H100 GPU
- 1 GPU node with 2 H100 GPU.

Storage: 291TB GPFS filesystem for both `home` and `scratch`.

Network:
- 10Gb/s ethernet from login nodes.
- 100Gb/s HDR Infiniband between compute nodes.

Scheduler: Slurm
