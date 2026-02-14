Create new user on remote nodes.

```bash
#!/bin/bash

# ===== Variables =====
user_name=""
uid=""
gid=""
temp_password="TempPassword123!"

# ===== Create group if it doesn't exist =====
if ! getent group "$gid" > /dev/null; then
    sudo groupadd -g "$gid" "$user_name"
fi

# ===== Create user with specific UID and GID =====
sudo useradd -u "$uid" -g "$gid" -m -s /bin/bash "$user_name"

# ===== Add user to sudo group =====
sudo usermod -aG sudo "$user_name"

# ===== Set temporary password (non-interactive) =====
echo "$user_name:$temp_password" | sudo chpasswd

# ===== Force password change on first login =====
# sudo chage -d 0 "$user_name"

echo "User $user_name created with UID=$uid and GID=$gid"
```

Mount 

```
sudo mkdir -p /efs
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport fs-0a1792d3c7c479e0d.efs.us-west-2.amazonaws.com:/ /efs
```

Copy files

```bash
/efs/xhuan192/setup_env/create_user.sh
/efs/xhuan192/setup_env/id_ed25519.pub
```

Create user on multiple hosts.

```bash
pssh -i -h hosts-aws.txt "bash /efs/xhuan192/setup_env/create_user.sh" 

pssh -i -h hosts-aws.txt \
"sudo mkdir -p /home/xhuan192/.ssh && \
sudo bash -c 'cat /efs/xhuan192/setup_env/id_ed25519.pub >> /home/xhuan192/.ssh/authorized_keys' && \
sudo chown -R xhuan192:xhuan192 /home/xhuan192/.ssh && \
sudo chmod 700 /home/xhuan192/.ssh && \
sudo chmod 600 /home/xhuan192/.ssh/authorized_keys"

```