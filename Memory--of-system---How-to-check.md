```bash
#!/usr/bin/env bash

echo "=== RAM ==="
free -h

echo
echo "=== CPU ==="
lscpu | grep -E "Model name|CPU\(s\)|Core\(s\)|Thread\(s\)|Socket\(s\)"

echo
echo "=== DISKS ==="
lsblk -o NAME,SIZE,TYPE,MOUNTPOINTS,MODEL

echo
echo "=== SSD OR HDD ==="
lsblk -d -o NAME,SIZE,ROTA,TYPE,MODEL

echo
echo "=== MOUNTED STORAGE ==="
df -h
```
