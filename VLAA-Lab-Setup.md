Use UCSC VPN.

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
/dev/nvme1n1p2                    1.9T  1.5T  334G  82% /
/dev/sdg1                         3.5T  3.1T  403G  89% /data2
/dev/sdf1                         3.5T  3.5T     0 100% /data1
```

**Do NOT** store any data, models, files, conda, pip packages to your home directory `/home/YOU_NAME`.

Store them in `/data1`, `/data2`, or `data3`.


## Install Conda

You need conda to install pytorch and other packages when using python. 

Suppose you install the conda in `/data1/YOUR_NAME/miniconda3`.

Edit **YOUR_NAME** to your name!!!!

```bash
INSTALL_CONDA_DIR=/data1/YOUR_NAME/

mkdir -p $INSTALL_CONDA_DIR
cd $INSTALL_CONDA_DIR

wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh -p $INSTALL_CONDA_DIR/miniconda3
```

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



