Create an instance; see the video.
There are multiple steps to follow

Connect via "SSH" the bottom of the console
Type in "Y" to Install driver, 

Merge disks into a giant one.

```bash
sudo apt update
sudo apt install lvm2

sudo pvcreate /dev/nvme1n1  /dev/nvme2n1 /dev/nvme3n1  /dev/nvme4n1  /dev/nvme5n1  /dev/nvme6n1  /dev/nvme7n1  /dev/nvme8n1  /dev/nvme9n1 /dev/nvme10n1 /dev/nvme11n1 /dev/nvme12n1 /dev/nvme13n1 /dev/nvme14n1 /dev/nvme15n1  /dev/nvme16n1

sudo vgcreate my_volume_group   /dev/nvme1n1  /dev/nvme2n1 /dev/nvme3n1  /dev/nvme4n1  /dev/nvme5n1  /dev/nvme6n1  /dev/nvme7n1  /dev/nvme8n1 /dev/nvme9n1 /dev/nvme10n1 /dev/nvme11n1 /dev/nvme12n1 /dev/nvme13n1 /dev/nvme14n1 /dev/nvme15n1  /dev/nvme16n1

sudo lvcreate -l 100%FREE -n my_logical_volume my_volume_group

sudo mkfs.ext4 /dev/my_volume_group/my_logical_volume

sudo mkdir /disk

sudo mount /dev/my_volume_group/my_logical_volume   /disk
```

Delete the instance after usage
Mark "Skip graceful shutdown"
Click delete