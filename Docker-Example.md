Start a container

```bash
docker run -td \
--gpus all \
--ipc=host \
--network host \
--ulimit memlock=-1 --ulimit stack=67108864 \
-v /data1:/mnt/data1 -v /data2:/mnt/data2 -v /home:/mnt/home \
--name ephemeral-container \
nvcr.io/nvidia/pytorch:24.06-py3

docker exec -it ephemeral-container bash   
# nvcr.io/nvidia/pytorch:25.06-py3, last nv image for cuda 12.x
```

No need to remapping users: use a trick: https://github.com/xk-huang/dotfiles/blob/main/scripts/open_container_shell_as_host_user.sh

Ref: https://github.com/xk-huang/kube_resource_config/blob/main/open_pod_shell_as_host_user.sh.

```bash
launch_script=https://raw.githubusercontent.com/xk-huang/dotfiles/refs/heads/main/scripts/open_container_shell_as_host_user.sh
docker exec -it -u 0:0 ephemeral-container \
bash -lc "$(curl -fsSL ${launch_script})" \
bash "$USER" "$(id -u)" "$(id -g)"
```

<details>
<summary>Full commands</summary>

```bash
docker exec -it -u 0:0 nvcr-pytorch bash -lc '
set -euo pipefail

user_name="$1"
user_uid="$2"
user_gid="$3"

# Caveat: package install and user management require the exec session to start as root.
if [ "$(id -u)" -ne 0 ]; then
  echo "container session must start as root" >&2
  exit 1
fi

# Track the supported package manager once so required and optional installs stay separate.
pkg_manager=""
if command -v apt-get >/dev/null 2>&1; then
  pkg_manager="apt-get"
elif command -v dnf >/dev/null 2>&1; then
  pkg_manager="dnf"
elif command -v yum >/dev/null 2>&1; then
  pkg_manager="yum"
fi

install_packages() {
  if [ "$#" -eq 0 ]; then
    return 0
  fi

  if [ -z "$pkg_manager" ]; then
    echo "missing packages: $*; no supported package manager was found" >&2
    exit 1
  fi

  if [ "$pkg_manager" = "apt-get" ]; then
    export DEBIAN_FRONTEND=noninteractive
    apt-get update
    apt-get install -y "$@"
  else
    "$pkg_manager" install -y "$@"
  fi
}

# Install sudo only when missing; package-manager support is intentionally narrow.
if ! command -v sudo >/dev/null 2>&1; then
  install_packages sudo
fi

# Install interactive tools independently so they do not depend on sudo being absent.
missing_tools=()
for tool in zsh tmux ffmpeg; do
  if ! command -v "$tool" >/dev/null 2>&1; then
    missing_tools+=("$tool")
  fi
done
if [ "${#missing_tools[@]}" -gt 0 ]; then
  install_packages "${missing_tools[@]}"
fi

# Fail fast if the base image lacks standard Linux account-management tools.
if ! command -v groupadd >/dev/null 2>&1 || ! command -v useradd >/dev/null 2>&1; then
  echo "groupadd and useradd are required in the container" >&2
  exit 1
fi

# Reuse an existing group for the gid when possible, otherwise create one.
group_name="$(getent group "$user_gid" | cut -d: -f1 || true)"
if [ -z "$group_name" ]; then
  if getent group "$user_name" >/dev/null 2>&1; then
    echo "group $user_name already exists with gid $(getent group "$user_name" | cut -d: -f3), expected $user_gid" >&2
    exit 1
  fi
  groupadd -g "$user_gid" "$user_name"
  group_name="$user_name"
fi

# Reuse the username only if its uid/gid already matches the host identity.
if getent passwd "$user_name" >/dev/null 2>&1; then
  if [ "$(id -u "$user_name")" != "$user_uid" ]; then
    echo "user $user_name already exists with uid $(id -u "$user_name"), expected $user_uid" >&2
    exit 1
  fi
  if [ "$(id -g "$user_name")" != "$user_gid" ]; then
    echo "user $user_name already exists with gid $(id -g "$user_name"), expected $user_gid" >&2
    exit 1
  fi
else
  uid_owner="$(getent passwd "$user_uid" | cut -d: -f1 || true)"
  if [ -n "$uid_owner" ]; then
    echo "uid $user_uid is already owned by $uid_owner" >&2
    exit 1
  fi
  useradd -m -u "$user_uid" -g "$group_name" -s /bin/bash "$user_name"
fi

# Ensure the login home exists and is owned by the mapped user.
home_dir="$(getent passwd "$user_name" | cut -d: -f6)"
if [ -z "$home_dir" ]; then
  home_dir="/home/$user_name"
fi
mkdir -p "$home_dir"
chown "$user_uid:$user_gid" "$home_dir"

# Grant passwordless sudo for the interactive session.
install -d -m 0755 /etc/sudoers.d
printf "%s ALL=(ALL) NOPASSWD:ALL\n" "$user_name" > "/etc/sudoers.d/90-$user_name"
chmod 0440 "/etc/sudoers.d/90-$user_name"

# Hand off to the mapped user as a login shell.
exec sudo -u "$user_name" -i
' bash "$USER" "$(id -u)" "$(id -g)"

# bash -c 'SCRIPT' ARG0 ARG1 ARG2
# bash -l, login shell, load startup files like rc
```

</details>

# Legacy

## Dockerfile

`./docker/dockerfile`:
```dockerfile
FROM nvcr.io/nvidia/pytorch:23.07-py3
# The version is torch==1.9.1
# nvcr.io/nvidia/pytorch:21.10-py3 torch:1.10.0a0+0aef44c
# nvcr.io/nvidia/pytorch:21.06-py3 torch:1.9.0a0+c3d40fd

COPY requirements.txt /tmp/requirements.txt

# Add grant sudo to host users that have sudo or docker.
RUN apt-get update && apt-get install -y sudo && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* && \
    echo "%docker ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers && \
    echo "%sudo ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers

RUN sed -i 's/^torch==1.9.1//' /tmp/requirements.txt && \
    pip install -r /tmp/requirements.txt && \
    rm -Rf /root/.cache/pip
```

`./docker/dockerfile.ignore`:
```
*
!requirements.txt
```


## Commands

```shell
IMAGE_NAME="unetr:240416"
docker build -t $IMAGE_NAME -f docker/dockerfile .

BASE_WS=$(pwd)
CONTAINER_NAME="240416-unetr-me"

docker run -td \
--gpus all \
--ipc=host \
--network host \
--ulimit memlock=-1 --ulimit stack=67108864 \
--user $(id -u ${USER}):$(id -g ${USER}) \
-v /etc/passwd:/etc/passwd:ro -v /etc/group:/etc/group:ro -v /etc/shadow:/etc/shadow:ro \
--group-add $(getent group docker | cut -d: -f3) --group-add $(getent group sudo | cut -d: -f3) \
-e USER=$USER \
-v $BASE_WS:$BASE_WS \
-w $BASE_WS \
--name $CONTAINER_NAME \
$IMAGE_NAME

docker exec -it $CONTAINER_NAME bash
```

NOTE: do not mount `$HOME`. Since some packages are installed in `$HOME/.local`. This may cause contradiction.
