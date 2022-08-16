# Visual Studio Code SSH targets

```bash
Host C3_frontend
  HostName 149.156.182.181
  User ubuntu

Host C3_backend
  HostName 30.30.30.8
  ProxyJump 149.156.182.181
  User ubuntu
```

# Disk space

Check if there is enough disk space for development (min 5 GB), call `df -h` if needed.
Usually, disk space is consumed by docker images and volumes. To remove all of them call simply:

```bash
docker system prune
```