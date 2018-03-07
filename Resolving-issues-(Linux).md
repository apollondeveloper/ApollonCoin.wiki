# Resolving issues
## virtual memory exhausted
1. Setup more swap space by issuing the following commands:
```
cd /
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

2. Edit /etc/sysctl.conf:
```
sudo nano /etc/sysctl.conf
```

Add the following line tot he bottom of the file:
> vm.swappiness=10

3. Edit /etc/fstab
```
sudo nano /etc/fstab
```

Add the following line tot he bottom of the file:
> /swapfile none swap sw 0 0

4. Reboot your machine
```
reboot
```