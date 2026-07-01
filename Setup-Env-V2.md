This is an example docs adapted from https://github.com/UCSC-VLAA/m1 and https://github.com/xk-huang/VecGlypher.

# ENV


zsh + Oh-my-zsh + Tmux.

- **WARNING**: I changed the default trigger key binding of tmux from `CTRL+B` to `CTRL+A` like https://hamvocke.com/blog/a-guide-to-customizing-your-tmux-conf/. And I also re-mapped `CTRL` to `Caps Locks`.

You can simply run this command to set it up:

```shell
# Install env to $HOME
bash -x -c "$(curl -fsSL https://raw.githubusercontent.com/xk-huang/dotfiles/main/scripts/setup_env_shell.sh)"

# Switch to zsh
bash -x -c "$(curl -fsSL https://raw.githubusercontent.com/xk-huang/dotfiles/main/scripts/update_bash_to_zsh.sh)"
```

The file can be accessed here: https://github.com/xk-huang/dotfiles/blob/main/scripts/setup_env_shell.sh.

Install env to custom env.

```
# Make sure directory exists
SETUP_HOME=/mnt/nfs/$USER/env
mkdir -p $SETUP_HOME

# Install env to custom directory
SETUP_HOME=/mnt/nfs/$USER/env bash -x -c "$(curl -fsSL https://raw.githubusercontent.com/xk-huang/dotfiles/main/scripts/setup_env_shell.sh)"

# Resume on new machines
SETUP_HOME=/mnt/nfs/$USER/env SKIP_TOOLS_INSTALL=1 bash -x -c "$(curl -fsSL https://raw.githubusercontent.com/xk-huang/dotfiles/main/scripts/setup_env_shell.sh)"

# Switch to zsh
SETUP_HOME=/mnt/nfs/$USER/env bash -x -c "$(curl -fsSL https://raw.githubusercontent.com/xk-huang/dotfiles/main/scripts/update_bash_to_zsh.sh)"
```

<details>
<summary>Install and resume env on custom path when shell home is different from $HOME</summary>

```
# Install
ENV_HOME=/mnt/nfs/$USER/env

HOME="$ENV_HOME" \
SETUP_HOME="$ENV_HOME" \
BOOTSTRAP_HOME="$ENV_HOME" \
bash -x -c "$(curl -fsSL https://raw.githubusercontent.com/xk-huang/dotfiles/main/scripts/setup_env_shell.sh)"


# Resume on new machines
ENV_HOME=/mnt/nfs/$USER/env

HOME="$ENV_HOME" \
SETUP_HOME="$ENV_HOME" \
BOOTSTRAP_HOME="$ENV_HOME" \
SKIP_TOOLS_INSTALL=1 \
bash -x -c "$(curl -fsSL https://raw.githubusercontent.com/xk-huang/dotfiles/main/scripts/setup_env_shell.sh)"


# Start zsh
ENV_HOME=/mnt/nfs/$USER/env

exec env \
HOME="$ENV_HOME" \
HOST="$(hostname)" \
HOSTNAME="$(hostname)" \
ZDOTDIR="$ENV_HOME" \
XDG_CONFIG_HOME="$ENV_HOME/.config" \
XDG_CACHE_HOME="$ENV_HOME/.cache" \
XDG_DATA_HOME="$ENV_HOME/.local/share" \
GITSTATUS_CACHE_DIR="$ENV_HOME/.cache/gitstatus" \
ZSH_TMUX_CONFIG="$ENV_HOME/.tmux.conf" \
PATH="$ENV_HOME/conda-usr/bin:$ENV_HOME/.local/bin:$ENV_HOME/local/usr/bin:$PATH" \
"$ENV_HOME/conda-usr/bin/zsh" -i
```

</details>


create a `.env` file by `touch .env`, add the following content, and change `???` variables by changing to your own ones.

```bash
cat >> .env << EOF
WANDB_API_KEY=xxx # your wandb api key
WANDB_PROJECT=m1 # your project name
WANDB_MODE=online # wandb mode: online, disabled, etc.
WANDB_ENTITY=xxx # your wandb username

HF_HOME=cache/
HF_TOKEN=xxx

OPENAI_API_KEY=xxx
CURATOR_CACHE_DIR=cache/curator
EOF
```

<details>
<summary> Load env function </summary>

```
# load dotenv file
function load_dotenv() {
    if [[ -f $1 ]]; then
        echo "Found dotenv file at $1.\nLoading environment variables from it."
        set -a
        source $1
        set +a
    else
        echo "No dotenv file found at: $1"
    fi
}
alias lde="load_dotenv"

if [[ -f .env ]]; then
    load_dotenv .env
else
    echo "No dotenv file found."
fi
```

</details>

## If `chsh` does not work

Add this to `~/.bashrc`

```
# Start zsh for interactive shells, with diagnostics when it is skipped.
if ! [ -t 1 ]; then
  echo "Not switching to zsh: stdout is not a terminal"
elif ! command -v zsh >/dev/null 2>&1; then
  echo "Not switching to zsh: zsh was not found"
elif [ -n "$ZSH_VERSION" ]; then
  echo "Not switching to zsh: already running zsh"
elif [ -n "$NO_ZSH" ]; then
  echo "Not switching to zsh: NO_ZSH is set"
else
  exec zsh
fi
```

Added the diagnostic auto-zsh block to ~/.bashrc.

To test normal behavior, open a new terminal or run: `exec bash`

To force staying in bash: `NO_ZSH=1 bash`

## Conda

If you do not have conda, install mini conda by the following commands. Change `??????` to your target path:

```shell
BASE_DIR=$HOME

wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -P /tmp
# interactive mode
# bash /tmp/Miniconda3-latest-Linux-x86_64.sh -p $BASE_DIR/miniconda3 
# without interactive mode
bash /tmp/Miniconda3-latest-Linux-x86_64.sh -p $BASE_DIR/miniconda3 -b

# If Exec format error
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh -P /tmp
bash /tmp/Miniconda3-latest-Linux-aarch64.sh -p $BASE_DIR/miniconda3 -b
```

Config the conda installation

```bash
source "/$BASE_DIR/miniconda3/bin/activate"

# double check the activation is the conda you want
conda info | grep "base environment"
```

Add the activation to `*rc` file, e.g., `~/.bashrc`, `~/.zshr`, etc.

```bash
source "/$BASE_DIR/miniconda3/bin/activate"
export PATH="/${BASE_DIR}/miniconda3/bin${PATH:+:$PATH}"
```
```bash
cat >> ~/.zshrc <<EOF
source "/${BASE_DIR}/miniconda3/bin/activate"
export PATH="/${BASE_DIR}/miniconda3/bin\${PATH:+:\$PATH}"
EOF
```


Tools

After you activate the conda environment, install the below tools.

```bash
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
    speedtest-cli \
    sysstat # This may not exist in aarch64



# Old stuff
# conda install -c auto -y \
#     pssh
```

Add the snippets to `*rc` files, e.g., `~/.bashrc`, `~/.zshr`, etc.

```bash
eval "$(zoxide init zsh)"
eval "$(fzf --zsh)"

alias ls='eza'
alias ll='eza -l --git'
alias la='eza -la --git'
alias tree='eza --tree'
alias f='fd'
alias ff='fd | fzf'
```
```bash
cat <<'EOF' >> ~/.zshrc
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

---

> End here...

---


Install pytorch and other libraries. We assume the cuda is 12.4.


```bash
conda create -y -n m1 python=3.10
source activate
conda activate m1

pip install --upgrade pip
pip install uv
uv pip install torch==2.5.1 torchvision==0.20.1 torchaudio==2.5.1 --index-url https://download.pytorch.org/whl/cu124

uv pip install -r requirements.m1.txt

# bug of 0.4.4.post1: https://github.com/sgl-project/sglang/issues/4404
uv pip install "sglang[all]==0.4.3.post2" --find-links https://flashinfer.ai/whl/cu124/torch2.5/flashinfer-python


uv pip install packaging ninja
ninja --version
if [[ $? = 0 ]]; then
    echo "Installing flash-attn"
    uv pip install flash-attn --no-build-isolation
else
    echo "Ninja Error, not installing"
fi
```

### gitignore

https://github.com/xk-huang/segment-caption-anything/blob/main/.gitignore

### clone github repo

```
git remote add upstream git@github.com:{}/{}.git
git fetch upstream
```

### Download Eval data

```bash
REPO_TYPE=dataset # model, dataset
LOCAL_DIR=misc/

# https://huggingface.co/datasets/UCSC-VLAA/m1_eval_data
REPO_URL=UCSC-VLAA/m1_eval_data

mkdir -p $LOCAL_DIR
huggingface-cli download --repo-type $REPO_TYPE --local-dir $LOCAL_DIR ${REPO_URL}
```
