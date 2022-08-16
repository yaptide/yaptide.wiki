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