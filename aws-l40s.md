Usage: https://docs.google.com/spreadsheets/d/1xEpMAyZw_wT4E0m9ByzQf_1ivQYIDZiZSFBi4T9xQLE/edit?gid=0#gid=0

Check ip

```bash
output_files=()
for node_id in `seq 0 1 7`; do
    target_node=aws-64-l40s-$node_id
    temp_file=$(mktemp)
    output_files+=($temp_file)
    (echo "=== $target_node ===" > $temp_file; 
    ssh -o StrictHostKeyChecking=no $target_node "hostname -i" \
    >> $temp_file) &
    sleep 0.3
done
wait
cat "${output_files[@]}"
rm "${output_files[@]}"
```

Install gpustat ncdu

```bash
output_files=()
for node_id in `seq 0 1 7`; do
    target_node=aws-64-l40s-$node_id
    temp_file=$(mktemp)
    output_files+=($temp_file)
    (echo "=== $target_node ===" > $temp_file; 
    ssh -o StrictHostKeyChecking=no $target_node "sudo apt update && sudo apt install -y ncdu gpustat" \
    >> $temp_file) &
    sleep 0.3
done
wait
cat "${output_files[@]}"
rm "${output_files[@]}"
```

create user:

```bash
USERNAME=
PASSWORD=

sudo useradd $USERNAME -ms /bin/bash
sudo usermod -aG sudo $USERNAME
# sudo passwd $USERNAME

PASSWORD=123
echo $USERNAME:$PASSWORD | sudo chpasswd


output_files=()
for node_id in `seq 0 1 7`; do
    target_node=xk-jump-aws-64-l40s-$node_id
    temp_file=$(mktemp)
    output_files+=($temp_file)
    (echo "=== $target_node ===" > $temp_file; 
    ssh -o StrictHostKeyChecking=no $target_node "whoami && pwd" \
    >> $temp_file) &
    sleep 0.3
done
wait
cat "${output_files[@]}"
rm "${output_files[@]}"
```

<details>
<summary></summary>

create user xiaoke
```bash
bash -c "$(curl -fsSL https://gist.githubusercontent.com/xk-huang/73d2c30f659795db5d38fe8cd88b1fdc/raw/3017d4f5305b6a7c5640764eacead1b48d0003d9/250320%2520aws%2520l40s%2520user%2520init.sh)"


output_files=()
for node_id in `seq 0 1 7`; do
    target_node=aws-64-l40s-$node_id
    temp_file=$(mktemp)
    output_files+=($temp_file)
    (echo "=== $target_node ===" > $temp_file; 
    ssh -o StrictHostKeyChecking=no $target_node 'bash -c "$(curl -fsSL https://gist.githubusercontent.com/xk-huang/73d2c30f659795db5d38fe8cd88b1fdc/raw/3017d4f5305b6a7c5640764eacead1b48d0003d9/250320%2520aws%2520l40s%2520user%2520init.sh)"' \
    >> $temp_file) &
    sleep 0.3
done
wait
cat "${output_files[@]}"
rm "${output_files[@]}"
```

mkdir from ubuntu
```bash
MYUSERNAME=xiaoke

output_files=()
for node_id in `seq 0 1 7`; do
    target_node=aws-64-l40s-$node_id
    temp_file=$(mktemp)
    output_files+=($temp_file)
    (echo "=== $target_node ===" > $temp_file; 
    ssh -o StrictHostKeyChecking=no $target_node "sudo mkdir -p /opt/dlami/nvme/$MYUSERNAME && sudo chown $MYUSERNAME:$MYUSERNAME /opt/dlami/nvme/$MYUSERNAME" \
    >> $temp_file) &
    sleep 0.3
done
wait
cat "${output_files[@]}"
rm "${output_files[@]}"
```

Install conda in xiaoke

```bash
output_files=()
for node_id in `seq 0 1 7`; do
    target_node=xk-jump-aws-64-l40s-$node_id
    temp_file=$(mktemp)
    output_files+=($temp_file)
    (echo "=== $target_node ===" > $temp_file; 
    ssh -o StrictHostKeyChecking=no $target_node 'bash -c "$(curl -fsSL https://gist.githubusercontent.com/xk-huang/73d2c30f659795db5d38fe8cd88b1fdc/raw/293a6c5547d13a502b4a7f8f1e2f1bad74a9687a/code_env.sh)"' \
    >> $temp_file) &
    sleep 0.3
done
wait
cat "${output_files[@]}"
rm "${output_files[@]}"
```


</details>





