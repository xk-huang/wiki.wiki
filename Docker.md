# Install NVIDIA Docker

If `nvidia-container-toolkit` is not installed, docker raises `docker: Error response from daemon: could not select device driver "" with capabilities: [[gpu]].`

Check if there is `nvidia-container-toolkit`. 

```shell
dpkg -l | grep nvidia
```

If not, install it:
(As of 040424) https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html
- Remember to configure it according to "Configuration".

# Official Docker Guide from NVIDIA

Official guide from NVIDIA for configure DGX with docker, incl. ip conflict, proxy, user permission for using docker, and container registry.
https://docs.nvidia.com/deeplearning/frameworks/preparing-containers/index.html

Official guide from NVIDIA for running docker
https://docs.nvidia.com/deeplearning/frameworks/user-guide/index.html
incl., the start command for user mapping, mounting file system.

A Docker image is built by stacking a sequence of layers.
When instantiating an image as a container, Docker adds a writable layer on the top of it.

# Docker for data science

https://www.data-mining.co.nz/docker-for-data-scientists/best_practices/

# Pull images

```bash
docker pull nvcr.io/nvidia/caffe2:17.10
```
The format is `[container_registry/][name_space/]image_name:tag`

# List container
```
docker ps -a
```
`-a` is recommended, in case there are hung jobs running or other performance problems.

# Using NVIDIA GPU
https://docs.nvidia.com/deeplearning/frameworks/user-guide/index.html#enable-gpu-support

Three ways so far to support GPU in docker.
They differ in flags, e.g., `--gpus`, `--runtime`, or `nvidia-docker`.

(As of 240428)After docker 19.03-CE, GPU is natively supported in docker.
- `nvidia-docker` is deprecated in Jan. 2024.
- The `nvidia-container-toolkit` takes over to support docker-native GPU usage.



# Mounting file system

Two types of data volume.
1) Docker data volume. Shared among container, but invisible to host. 
2) Host data volume. The host filesystem.

```bash
-v <External FS Path>:<Container FS Path>[:options] \
```
1) Docker data volume. The name of the volume. e.g., `-v data:/imagedata`
2) Host data volume. The absolute path. e.g., `/raid/imagedata:/images`
Common option is read-only, `ro`

Once mounting, we can split the data and code from the container,

Note about safety:
>The user has root privileges with Docker, therefore you can mount almost anything from the host system to anywhere in the container.

# Network: Mapping ports

Using host network `--network=host`
- Or short for `--net`

Map the port `-p $HOST_PORT:$CONTAINER_PORT`

# Shared Memory

PyTorch uses shared memory to do inter process communication.
CUDA does the same in NVIDIA Collective Communications Library (NCCL)

Docker by default has 64MB shared memory which is insufficient.

There are two options
1) Increase shared memory limit: `--shm-size=1g`.
2) Use shared memory from host, `--ipc=host`. (security implications)

# GPU specification

After 19.03-CE
```bash
docker run --gpus"device=0,1"
```

In `nvidia-docker[2]`
Use env variable: `NV_GPU=0,1`

# Container life time

Show exited containers: 
```shell
docker ps --all --size --filter Status=exited
```
Show logs of an exited container:
```
docker logs $CONTAINER_ID
```
Extract file:
```
Docker cp $CONTAINER_ID:/path/to/file /path/on/host
```
Start and exited container:
```
docker start $CONTAINER_ID
```
Restart a container:
```
docker restart $CONTAINER_ID
```
Commit a container with the written layer:
```
docker commit $CID $IMAGE_NAME:$IMAGE_TAG
```

# CUDA layer

CUDA layer contains CUDA runtime, which includes CUDA toolkit and shared libraries but no compiler.
and CUDA toolkit additionally contains the compiler.
The underlying library is CUDA Basic Linear Algebra Subroutines library (cuBLAS), whose key computation is generalized matrix-matrix multiplication (GEMM)


# Deep learning libraries layer (SDK)

NCCL

NVIDIA® Collective Communications Library ™ (NCCL), called for "Nickel".
It supports `AllReduce`, `Broadcast`, `Reduce`, `AllGather`, `ReduceScatter` primitives

It supports interconnect technologies like PCIe, NVLink, InfiniBand, IP Socket.

The API is written in C, following the convention of Message Passing Interface (MPI)

# Build image with GPU

> Make sure the build scripts executed by the Dockerfile specify the GPU architectures.
> Failure to do so may result in the container being optimized only for the GPU architecture on which it was built

# Dockerfile and docker build

Build context

The location of dockerfile and its ignore:
By default, both `Dockerfile` and `.dockerignore` are under the top directory.

Besides, both files can be stored in directory, but the `.dockerignore` file needs to be renamed into `$Dockerfile_name.dockeringore`.
- Since by default, `docker build` load the global `.dockerignore` file.
https://docs.docker.com/build/building/context/#filename-and-location
```
├── docker
│   ├── build.Dockerfile
│   ├── build.Dockerfile.dockerignore
│   ├── lint.Dockerfile
│   ├── lint.Dockerfile.dockerignore
│   ├── test.Dockerfile
│   └── test.Dockerfile.dockerignore
```
Then build with `docker build [OPTIONS] PATH | URL | -`
- The relative or absolute path to a local directory
- A remote URL of a Git repository, tarball, or plain-text file
- A plain-text file or tarball piped to the `docker build` command through standard input
- By default, the context path is `.`.


`COPY`
The source file in `COPY` is the files under the context path.
According to the error message when copy not existed files (writing `*` in `.dockerignore` to ignore all files), the missing file is under root like `/xxx.yyy`.
The files are sent to `docker-daemon` and `docker` copies the files to the root directory in a temporary runtime filesystem.

`ADD`
It additionally supports URL, which can be download, and tar archives, which can be extracted.

`ENTRYPOINT` and `CMD`
It specifies the default executable for a Docker container.
Two format, "exec" and "shell" form
e.g., `ENTRYPOINT ["/usr/bin/java", "-jar", "/opt/myapp/app.jar"]` or `ENTRYPOINT /usr/bin/java -jar /opt/myapp/app.jar`

`CMD` can be used to specify the arguments
```
ENTRYPOINT ["/usr/bin/java", "-jar", "/opt/myapp/app.jar"]  
CMD ["--help"]  
```
It can be used solely with executable.
But if you want to rewrite the arguments, you need to add the executable as well in `CMD`, which is verbal. In contrast,  the executable is not needed in `ENTRYPOINT`.

`apt-get`
Remember to remove the updated apt list.
- Otherwise, according to `docker history`, it would take additional ~200 MB storage
```dockerfile
RUN apt-get update && apt-get install -y \
    package-bar \
    package-baz \
    package-foo  \
    && rm -rf /var/lib/apt/lists/* && apt-get clean \
```
More best practice can be found in https://docs.docker.com/develop/develop-images/instructions/.
Also see, https://www.data-mining.co.nz/docker-for-data-scientists/best_practices/

`pip`
```shell
rm -Rf /root/.cache/pip
```
Also see, https://www.data-mining.co.nz/docker-for-data-scientists/best_practices/

Squash into one layer while build
`docker build --squash`


Show the building history:
`docker history your_image_name`

# Remapping username in container (thus no `root` when running processes in the container)

[Update: 26/03/21] Just use host-level script to create the user and permission in the container! See https://github.com/xk-huang/DataStudio-dev/blob/main/dev/scripts/infer_kimi_k2p5/kube_resource_config/exec_pod_as_host_user_simple.sh

---

search "docker nvidia container username mapping"

Official guide from NVIDIA for running docker with a specified user.
https://docs.nvidia.com/deeplearning/frameworks/user-guide/index.html
> Unless otherwise specified, the user inside the container is the root user. When running within the container, files created on the host operating system or network volumes can be accessed by the root user. This is unacceptable for some users and they will want to set the ID of the user in the container.
```shell
docker run --gpus all -ti --rm -u $(id -u):$(id -g) nvcr.io/nvidia/<repository>:<container version>
```
The drawback is warning of `I have no name!` in the prompt, which can be safely ignored.


(Hack)  When we build the image, install `sudo` and add the permission for all users.

My advanced solution. The most flexible one. But it requires `docker` (or `sudo`) group permission.
- Modified from  https://yolomax.com/lab/skills/docker/
```dockerfile
# Ggrant sudo to host users that have sudo or docker.
RUN apt-get update && apt-get install -y sudo && \
    rm -rf /var/lib/apt/lists/* && \
    echo "%docker ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers && \
    echo "%sudo ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers
```
(The syntax of `/etc/sudoers`: `user host=(run_as_user: from_group) commands`. See https://zhuanlan.zhihu.com/p/632737024)
Start the container by mounting `/etc/{passwd,group,shadow}` and add groups to container:
It is an old problem that docker fail to load `/etc/groups` file even though it is mounted.
- See https://stackoverflow.com/questions/65146644/linux-user-groups-missing-when-user-mounted-to-container and https://github.com/moby/moby/issues/26840#issuecomment-249056544.
```shell
docker build -t test-sudo -f docker/dockerfile .

docker run -it --rm \
--user $(id -u ${USER}):$(id -g ${USER}) \
-v /etc/passwd:/etc/passwd:ro -v /etc/group:/etc/group:ro -v /etc/shadow:/etc/shadow:ro \
--group-add $(getent group docker | cut -d: -f3) --group-add $(getent group sudo | cut -d: -f3) \
test-sudo:latest bash
```


An alternative solution is to use `ARGS` and `docker --build-args` to explicitly write this user's information into the container.
It is less flexible as it restrict the user. 
But it does not requires `sudo` group. (Note that usually you have `docker` group permission.)
but if you do not have sudo, this method grants it to you in the container.
```dockerfile
# Grant sudo to a specific user.
ARG UNAME=bob
RUN apt-get update && apt-get install -y sudo && \
    rm -rf /var/lib/apt/lists/* && \
    echo "$UNAME ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers
```
Still need to mound `/etc/{passwd,group,shadow}`, but there is no need to add groups.
```shell
docker build -t test-sudo -f docker/dockerfile --build-arg UNAME=$USER .

docker run -it --rm \
--user $(id -u ${USER}):$(id -g ${USER}) \
-v /etc/passwd:/etc/passwd:ro -v /etc/group:/etc/group:ro -v /etc/shadow:/etc/shadow:ro \
test-sudo:latest bash
```


One more method. If you do not want to mount or add groups:
- https://stackoverflow.com/questions/44683119/dockerfile-replicate-the-host-user-uid-and-gid-to-the-image
It is the least flexible one as it restrict the user. (Note that usually you have `docker` group permission.)
It grants sudo to you in the container as well. Meanwhile there is no need to mount or add groups.
```dockerfile
# Grant sudo to a specific user.
ARG UNAME=bob
ARG UID=1000
ARG GID=1000
USER $UNAME
RUN apt-get update && apt-get install -y sudo && \
    rm -rf /var/lib/apt/lists/* && \
    echo "$UNAME ALL=(ALL:ALL) NOPASSWD:ALL" >> /etc/sudoers && \
    groupadd -g $GID -o $UNAME && \
    useradd -m -u $UID -g $GID -o -s /bin/bash $UNAME
USER $UNAME # to avoid --user $(id -u ${USER}):$(id -g ${USER})
```
No need to mount or add groups
```shell
docker build -t test-sudo -f docker/dockerfile --build-arg UNAME=$USER --build-arg UID=$(id -u $USER) --build-arg GID=$(id -g $USER) .

docker run -it --rm \
test-sudo:latest bash
```

User remap, an advanced method, is not recommended so far.
https://docs.docker.com/engine/security/userns-remap/
https://gist.github.com/heyfluke/b8372df866ec2584f9a51ca7d7fe9ebb
https://blog.csdn.net/brhiker/article/details/107507983



## No locally stored user info

Write your user info first.

```shell
mkdir -p misc
cat /etc/passwd >> misc/passwd
getent passwd $USER >> misc/passwd

BASE_DIR=$(pwd)
IMAGE_NAME="methylformer:240806"
CONTAINER_NAME="240806-methylformer-xiaoke"

docker build -t $IMAGE_NAME -f docker/dockerfile .

docker run -td  \
--gpus all \
--ipc=host \
--network host \
--ulimit memlock=-1 --ulimit stack=67108864 \
--user $(id -u ${USER}):$(id -g ${USER}) \
--group-add $(getent group docker | cut -d: -f3) --group-add $(getent group sudo | cut -d: -f3) \
-v $(realpath misc/passwd):/etc/passwd:ro  \
-v $BASE_DIR:$BASE_DIR \
-w $(pwd) \
--name $CONTAINER_NAME  \
$IMAGE_NAME


CONTAINER_NAME="240806-methylformer-xiaoke"
docker exec -it $CONTAINER_NAME bash
```

# Extend container

If you do not want to install the dependency in `pip install`, add `--no-deps`.
e.g., the pip want to uninstall the optimized torch and install an unoptimized one.

It is also possible to split the `virtualenv` out of the container, but I think it is trivial for deep learning research, as we do not need to switch env frequently. https://docs.nvidia.com/deeplearning/frameworks/user-guide/index.html#keras_creating

> Do not install an NVIDIA driver into the Docker image at Docker build time.

# VNC Desktop

https://github.com/avolkov1/docker-headless-vnc-container

# Export, Save, Import, and Squash
https://docs.nvidia.com/deeplearning/frameworks/user-guide/index.html#port-flatten

`docker export/save/import`
`export` is for container
`save` is for image

`docker-squash` merge all layers in an existing image into one layer
`docker build --squash`
# Building binary during runtime

Check `https://github.com/NVlabs/nvdiffrec/tree/main/docker`

It uses `docker commit` and `docker run --cidfile`.
e.g.,
```shell
docker run --cidfile /tmp/tmp.cid ...
docker commit $(< /tmp/tmp.cid) $CONTAINER_NAME:$CONTAINER_TAG
```
- No `--rm`, the finished docker container would not be deleted.

# Build image in China
Need to set proxy in the Dockerfile.
Refer to https://github.com/xk-huang/nvdiffrec-human/blob/main/docker/Dockerfile
#  Command Snippets

```shell
docker image ls # equal to docker images
docker images -f dangling=true

docker rmi 
docker image prune

docker build --no-cache

docker container prune


docker run -td \
--gpus all \
--network host \
--ipc=host \
--ulimit memlock=-1 --ulimit stack=67108864 \
--user $(id -u ${USER}):$(id -g ${USER}) \
-e HOME=$HOME -e USER=$USER \
-v $HOME:$HOME \
-v ... \
-w /path/to/your/workspace/ \
--name your_container_name \
your_docker_image
# -w $(pwd)
# If you want to use docker, see [[#Remapping username in container (thus no `root` when running processes in the container)]]. Modify `--user` as well.

# --ipc=host can be changed into `--shm-size=1g`
docker run -it --rm \
...

docker exec -it your_container_name

docker stop your_container_name && docker rm your_container_name
# or
docker rm -f your_container_name


# Other flags
# --cidfile, save the container id to a file.
# --env-file, read a file of env variables.
# --entrypoint, rewrite entrypoint, e.g., `--entrypoint=zsh`
```

