## Good resources to ramp-up

"The Missing Semester of Your CS Education"
- https://missing.csail.mit.edu/
- Teach you the basic tools to survive wild west of CS

"The Good Research Code Handbook"
- https://goodresearch.dev/
- Now you know how to use git to track file updates, manage the dev environment, write research code, and more.

"How To Ask Questions The Smart Way"
- http://www.catb.org/~esr/faqs/smart-questions.html
- Learn how to ask questions. Save your time, save others as well. 
- "Better teach a man how to fish than give him fish" (授人以渔不如授人以渔).

"https://teachyourselfcs.com/"

## Before you start

Use UCSC VPN.

The storage of home is limited.

Do not install conda, save data at home `~/`! Store them in `/data1`, `/data2`, or `data3`.

Clean `.cursor-server`, `.cache`, `.vscode-server`, `.conda` at home regularly, they take a lot of storage!



## SSH config


Add the configuration to `~/.ssh/config`.

Edit `User WHOAMI` below to your username!

Then connect to the servers: `ssh ucsc-vlaa-01`.

```ssh_config
host ucsc-vlaa-01
    hostname vlaa-01.be.ucsc.edu
host ucsc-vlaa-02
    hostname vlaa-02.be.ucsc.edu
Host ucsc-vlaa-03
    Hostname vlaa-03.be.ucsc.edu
Host ucsc-vlaa-04
    Hostname vlaa-04.be.ucsc.edu
Host ucsc-vlaa-05
    Hostname vlaa-05.be.ucsc.edu
Host ucsc-vlaa-06
    Hostname vlaa-06.be.ucsc.edu
Host ucsc-vlaa-07
    Hostname vlaa-07.be.ucsc.edu
Host ucsc-vlaa-08
    Hostname vlaa-08.be.ucsc.edu
Host ucsc-vlaa-09
    Hostname vlaa-09.be.ucsc.edu
Host ucsc-vlaa-10
    Hostname vlaa-10.be.ucsc.edu
Host ucsc-vlaa-11
    Hostname vlaa-11.be.ucsc.edu
Host ucsc-vlaa-12
    Hostname vlaa-12.be.ucsc.edu

Host ucsc-vlaa-01 ucsc-vlaa-03 ucsc-vlaa-04 ucsc-vlaa-05 ucsc-vlaa-06 ucsc-vlaa-07 ucsc-vlaa-08 ucsc-vlaa-09 ucsc-vlaa-10 ucsc-vlaa-11 ucsc-vlaa-12
    User WHOAMI
```

## Storage

```
/dev/nvme0n1p2  1.8T  1.6T   83G  96% /
/dev/sdc1       3.5T  3.4T   27G 100% /data3
/dev/sda1       3.5T  3.1T  337G  91% /data1
/dev/sdb1       3.5T  3.4T  5.9G 100% /data2
```

**Do NOT** store any data, models, files, conda, pip packages to your home directory `/home/YOU_NAME`.

Store them in `/data1`, `/data2`, or `data3`.


## Install Conda

You need conda to install pytorch and other packages when using python. 

Suppose you install the conda in `/data1/YOUR_NAME/miniconda3`.

Edit **YOUR_NAME** to your name!!!!

```bash
YOUR_NAME=vlaa_lab_mate
INSTALL_CONDA_DIR=/data1/"${YOUR_NAME}"/misc/miniconda3

mkdir -p $INSTALL_CONDA_DIR
cd $INSTALL_CONDA_DIR

wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh -b -p $INSTALL_CONDA_DIR
```
> -b — batch mode, meaning don't ask me any questions during installation; just install with default settings.
> -p /some/path — prefix; this tells it where to install Miniconda (i.e., the install location).
If conda is not initialized.

```
conda init bash
# conda init zsh
```
exit the shell with `exit`, and re-enter.

## CUDA

CUDA 12.4 has been installed in `/usr/local/cuda`.

Add the paths to your `~/.bashrc`, `~/.zshrc`, etc.:
```bash
export PATH=$PATH:/usr/local/cuda/bin
export LD_LIBRARY_PATH=${LD_LIBRARY_PATH:+$LD_LIBRARY_PATH:}/usr/local/cuda/lib64
```



