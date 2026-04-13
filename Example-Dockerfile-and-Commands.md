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
IMAGE_NAME="nvcr.io/nvidia/pytorch:24.06-py3"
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
