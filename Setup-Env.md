## Before We Start

Definitely check this lecture [The Missing Semester of Your CS Education - MIT](https://missing.csail.mit.edu/)!
It covers most of the content in this wiki.



## Prepare Account

### Create SSH key
First, you need to create your own ssh key on you local machine (like the one you are using, not the server located somewhere you do not know).

Here is a small test, if you do not know what is `~/.ssh/id_rsa.pub` or `~/.ssh/id_ed25519.pub`,
you will need to first read this [tutorial from Github](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) (Or any other tutorials you like, just search ssh, server, deep learning). 
It will guide your through the process of generating keys, upload keys, and connect server with ssh. Or you can search the Internet.

(Note that I usually do not set `passphrase` when creating the ssh key.)

If you have known the concept already, I have prepared the commands for you:

```bash
# Create a pair of ssh keys
# Change `ANY_STING`. It is typically your email.
ssh-keygen -t ed25519 -C ANY_STING 
# Hit [enter] all the way down, as I usually do not set the `passphrase`.

# -f ./id_ed25519, to specify key path if you do not want to save in the default path `~/.ssh/`.

# This will show your public key, copy it down for later usage.
ssh-keygen -y -f ~/.ssh/id_ed25519
# Or just open the file `~/.ssh/id_ed25519.pub`
```

Copy your public key to the remote server:

```shell
ssh-copy-id -i ~/.ssh/id_ed25519 SOME_REMOTE_SERVER
```


### Create account on the remote server

(If you already have an account on the server, skip this section.)

After accessing the remote cluster, we need to create our own accounts:

1. First, run `sudo -i` to enter the root mode.

2. Then, edit the script below, add `PASSWORD` to whatever you like, add `USER_NAME`, and add `SSH_PUB_KEY`.
    - Note that you can access your **local** ssh key by open the `~/.ssh/id_*.pub` file (Check the end of [Create SSH key](https://github.com/xk-huang/wiki/wiki/Setup-Env#create-ssh-key)).
    - An example: `PASSWORD=My_eVERY_H@Rd_P@33W0rd`, `USER_NAME=monkey`, `SSH_PUB_KEY='ssh-ed25519 ??? true_monkey@gmail.com'`.
    - Use `useradd ... -d /path/to/my/new/home` to change you home directory to another one.

```shell
PASSWORD=
USER_NAME=
SSH_PUB_KEY=

useradd $USER_NAME -ms /bin/bash 
# useradd ... -d /path/to/my/new/home, use another directory as you home directory.

echo "${USER_NAME}:${PASSWORD}" | chpasswd

docker
if [[ $? == 0 ]]; then
    echo "Has docker"
    usermod -aG docker $USER_NAME
else
    echo "No docker"
fi
# usermod -aG sudo $USER_NAME

su $USER_NAME
mkdir $HOME/.ssh -p
touch $HOME/.ssh/authorized_keys
echo "$SSH_PUB_KEY" >> $HOME/.ssh/authorized_keys
chmod 700 $HOME/.ssh/
chmod 600 $HOME/.ssh/authorized_keys
```

After you finish editing, copy the edited commands and run it.

Finally, exit the current shell (CTRL+D or type in `exit`),
and login your account by `ssh USER_NAME@SERVER_IP`.



## Connect Remote Servers (Easily)

Open the local file (on your computer!) `~/.ssh/config`.

Add these lines into it.
Edit `USER_NAME` with your user name.
You can add more servers just follow this format.

```ssh_config
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 30
    ControlMaster auto
    ControlPath ~/.ssh/ssh_mux-%r@%h:%p
    ControlPersist 1h

Host my_super_fast_server_1
    HostName 12.34.56.78

Host my_super_fast_server_2
    HostName 12.34.56.79

Host my_super_fast_server_3
    HostName 12.34.56.79

# add more servers here, just follow the format
# remember to add the news ones below.
Host my_super_fast_server_1 my_super_fast_server_2 my_super_fast_server_3
    User USER_NAME
    Port 22
    ForwardAgent yes
```

Connect the server like `ssh my_super_fast_server_1`.

### Jump Host

(If the remote server can be accessed via internet, skip this section.)

When your remote servers are out of the network, you can try to jump host to forward your connection.

The only difference is that we edit the `Host` and add a new jump host:

```ssh_config
Host my_super_fast_server_3-jump
    HostName 12.34.56.79

Host ... my_super_fast_server_3-jump
    User USER_NAME
    Port 22
    ForwardAgent yes
    ProxyCommand ssh -W %h:%p jump-machine

Host jump-machine
    HostName 8.210.160.55
    User USER_NAME
    Port ???
    ForwardAgent yes
```

Connect the server like `ssh my_super_fast_server_3-jump`.


### Forward ssh key

Edit `~/.ssh/config`, add the` ForwardAgent yes` line 

```
Host xxx
    ForwardAgent Yes
```

Make sure `ssh-agent` is installed.

```
# Optional
# eval "$(ssh-agent -s)"
# Output：Agent pid xxxxx

ssh-add ~/.ssh/YOUR_SSH_PRIVATE_KEY
# Output：Identity added: YOUR_SSH_PRIVATE_KEY (xxxx)
```

(NOT RECOMMENDED) Add it to `~/.bashrc` or other `rc` files.

```
eval "$(ssh-agent -s)" > /dev/null 2>&1 && ssh-add ~/.ssh/YOUR_SSH_PRIVATE_KEY > /dev/null 2>&1
```


## Where to Put My Code and Data

Usually, your default path is `/home/$USERNAME`.
However, the system disk can be jammed easily if you store all in home.
We can save the data and code in other places like `/mnt/disk_1` (it depends on the path where the disk is mounted).
Use `df -h` to check the path and save your code and data accordingly.

DO NOT INSTALL `conda`/`miniconda` in home!!!

DO NOT INSTALL `conda`/`miniconda` in home!!!

DO NOT INSTALL `conda`/`miniconda` in home!!!

## Try my dev env!

I use zsh + Oh-my-zsh + Tmux to boost my development experience.

- **WARNING**: I changed the default trigger key binding of tmux from `CTRL+B` to `CTRL+A` like https://hamvocke.com/blog/a-guide-to-customizing-your-tmux-conf/. And I also re-mapped `CTRL` to `Caps Locks`.

You can simply run this command to set it up:

```shell
bash -c "$(curl -fsSL https://raw.githubusercontent.com/xk-huang/dotfiles/main/scripts/setup_env.sh)"
```

The file can be accessed here: https://github.com/xk-huang/dotfiles/blob/main/scripts/setup_env.sh.

<details>
<summary> To update env </summary>

```shell
bash -c "$(curl -fsSL https://raw.githubusercontent.com/xk-huang/dotfiles/main/scripts/update_env.sh)"
```

</details>