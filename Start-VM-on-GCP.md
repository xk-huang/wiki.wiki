Connect CB, login with UCSC account.
Click "Access CloudBank Billing Accounts".
Then login GCP.

Create an instance.
There are multiple steps to follow. (may see the video: https://drive.google.com/file/d/19YSIdXXhQbo-GLnP7YvBG6Ev8Dr0iziE/view?usp=sharing)

Create Instance
1. Click "GPUs", choose GPU type, number of GPUs
2. "OS and storage", "Change", "Operating system" -> "Deep Learning on Linux", "Version" -> search "pytorch", all the way down and use the latest one, "Size" -> 200. "Show Adcanced Configuration" -> "Deletion rule" -> "Keep boot disk". "Select".
3. "Advanced", "Provisoning model" -> "Spot", the hourly price should be 20.45 for 8xH100.

Connect via "SSH" the bottom of the console。

Type in "y" and hit enter to Install driver, 

Check driver

```bash
nvidia-smi
```

(start persistent mode: `sudo nvidia-persistenced`)

Merge disks into a giant one.

```bash
sudo apt update
sudo apt -y install lvm2

sudo pvcreate /dev/nvme1n1  /dev/nvme2n1 /dev/nvme3n1  /dev/nvme4n1  /dev/nvme5n1  /dev/nvme6n1  /dev/nvme7n1  /dev/nvme8n1  /dev/nvme9n1 /dev/nvme10n1 /dev/nvme11n1 /dev/nvme12n1 /dev/nvme13n1 /dev/nvme14n1 /dev/nvme15n1  /dev/nvme16n1

sudo vgcreate my_volume_group   /dev/nvme1n1  /dev/nvme2n1 /dev/nvme3n1  /dev/nvme4n1  /dev/nvme5n1  /dev/nvme6n1  /dev/nvme7n1  /dev/nvme8n1 /dev/nvme9n1 /dev/nvme10n1 /dev/nvme11n1 /dev/nvme12n1 /dev/nvme13n1 /dev/nvme14n1 /dev/nvme15n1  /dev/nvme16n1

sudo lvcreate -l 100%FREE -n my_logical_volume my_volume_group

sudo mkfs.ext4 /dev/my_volume_group/my_logical_volume

sudo mkdir /disk

sudo mount /dev/my_volume_group/my_logical_volume   /disk
```
Check disk

```
df -h
```

Delete the instance when ending usage.

Mark "Skip graceful shutdown".

Click delete.

# Misc

ssh forward agent keys:

```bash
ssh -A xxx.xxx.xxx.x
```