# Common

## Visual Studio Code SSH targets

```bash
Host C3_frontend
  HostName 149.156.182.181
  User ubuntu

Host C3_backend
  HostName 30.30.30.8
  ProxyJump C3_frontend
  User ubuntu
```

## Disk space

Check if there is enough disk space for development (min 5 GB), call `df -h` if needed.
Usually, disk space is consumed by docker images and volumes. To remove all of them call simply:

```bash
docker system prune
```

# Work on an issue

## Create a directory dedicated to your issue, suffixing it with your initials

```bash
mkdir $HOME/issue_137_lg
cd $HOME/issue_137_lg
```