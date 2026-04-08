
Mount 

```
sudo mkdir -p /efs
sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport fs-0a1792d3c7c479e0d.efs.us-west-2.amazonaws.com:/ /efs
```

Create new user on remote nodes with the script `setup_env/create_user.sh`.

```bash
#!/bin/bash

# ===== Variables =====
user_name=""
uid=""
gid=""
temp_password="$(openssl rand -base64 16)"

# ===== Create group if it doesn't exist =====
if ! getent group "$gid" > /dev/null; then
    sudo groupadd -g "$gid" "$user_name"
fi

# ===== Create user with specific UID and GID =====
sudo useradd -u "$uid" -g "$gid" -m -s /bin/bash "$user_name"

# ===== Add user to sudo group =====
sudo usermod -aG sudo "$user_name"
# echo "${user_name} ALL=(ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/${user_name} && sudo chmod 440 /etc/sudoers.d/${user_name}
# sudo -l -U ${user_name}

# ===== Set temporary password (non-interactive) =====
echo "$user_name:$temp_password" | sudo chpasswd

# ===== Force password change on first login =====
# sudo chage -d 0 "$user_name"
sudo chage -d -1 "$user_name"

echo "User $user_name created with UID=$uid and GID=$gid"
```


Copy files

```bash
user_name=""
/efs/${user_name}/setup_env/create_user.sh
/efs/${user_name}/setup_env/id_ed25519.pub
/efs/${user_name}/setup_env/install_conda.sh
```

Create conda env with `/efs/${user_name}/setup_env/setup_conda.sh`
```
#!/bin/bash
set -euo pipefail

bash -c "$(curl -fsSL https://raw.githubusercontent.com/xk-huang/dotfiles/main/scripts/setup_env_shell.sh)"

wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -P /tmp

# without interactive mode
bash /tmp/Miniconda3-latest-Linux-x86_64.sh -p $HOME/miniconda3 -b -u

grep -qxF 'export PATH="$HOME/miniconda3/bin:$PATH"' ~/.zshrc || \
echo 'export PATH="$HOME/miniconda3/bin:$PATH"' >> ~/.zshrc

source /$HOME/miniconda3/bin/activate

# double check the activation is the conda you want
conda info | grep "base environment"


# accept conda
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/main
conda tos accept --override-channels --channel https://repo.anaconda.com/pkgs/r

conda install -c conda-forge -y \
    gpustat \
    codex \
    ncdu \
    ripgrep \
    fd-find \
    zoxide \
    fzf \
    eza \
    dust \
    bat \
    git-delta \
    sd \
    hyperfine \
    tldr \
    neovim \
    yazi \
    unzip \
    jq \
    iotop \
    sysstat \
    speedtest-cli

grep -q "zoxide init zsh" ~/.zshrc || cat << 'EOF' >> ~/.zshrc

eval "$(zoxide init zsh)"
eval "$(fzf --zsh)"

alias ls='eza'
alias ll='eza -l --git'
alias la='eza -la --git'
alias tree='eza --tree'
alias f='fd'
alias ff='fd | fzf'

EOF
```

Create user and set it up on multiple hosts.

```bash
user_name=""
pssh -i -h hosts-aws.txt "bash /efs/${user_name}/setup_env/create_user.sh" 

# config ssh-key
pssh -i -h hosts-aws.txt \
"sudo mkdir -p /home/${user_name}/.ssh && \
sudo bash -c 'cat /efs/${user_name}/setup_env/id_ed25519.pub >> /home/${user_name}/.ssh/authorized_keys' && \
sudo chown -R ${user_name}:${user_name} /home/${user_name}/.ssh && \
sudo chmod 700 /home/${user_name}/.ssh && \
sudo chmod 600 /home/${user_name}/.ssh/authorized_keys"

# config sudo
pssh -i -h hosts-aws.txt \
"echo '${user_name} ALL=(ALL) NOPASSWD: ALL' | sudo tee /etc/sudoers.d/${user_name} > /dev/null && sudo chmod 440 /etc/sudoers.d/${user_name} && sudo visudo -cf /etc/sudoers.d/${user_name}"

pssh -i -h hosts-aws.txt "bash /efs/${user_name}/setup_env/install_conda.sh"
```

<details>
<summary>Example</summary>

```bash
user_name=

sudo mkdir -p /home/${user_name}/.ssh && \
curl -L https://gist.githubusercontent.com/xk-huang/cfa0e4689f1a91dfb194a4b037a0d85a/raw \
  | tr -d '\r' | sudo tee -a /home/${user_name}/.ssh/authorized_keys && \
sudo chown -R ${user_name}:${user_name} /home/${user_name}/.ssh && \
sudo chmod 700 /home/${user_name}/.ssh && \
sudo chmod 600 /home/${user_name}/.ssh/authorized_keys
```

</details>