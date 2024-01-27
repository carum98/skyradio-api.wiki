Can verify that there is no active swap using the free utility:
```bash
free -h
```

Create swap file
```bash
fallocate -l 1G /swapfile
```

Check file
```bash
ls -lh /swapfile
```

Make the file only accessible to root by typing:
```bash
chmod 600 /swapfile
```

can now mark the file as swap space by typing:
```bash
mkswap /swapfile
```

After marking the file, we can enable the swap file, allowing our system to start using it:
```bash
swapon /swapfile
```

Verify that the swap is available by typing:
```bash
swapon --show
```
