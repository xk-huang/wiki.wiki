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




