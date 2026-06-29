```bash

echo "=== RAM ==="
free -h

echo "=== CPU ==="
lscpu | grep -E "Model name|CPU\(s\)|Core\(s\)|Thread\(s\)|Socket\(s\)"

echo "=== DISKS ==="
lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS,MODEL

echo "=== SSD OR HDD ==="
lsblk -d -o NAME,SIZE,ROTA,TYPE,MODEL

echo "=== MOUNTED STORAGE ==="
df -h

```
