```bash
sudo vi /etc/docker/daemon.json
{
  "registry-mirrors": [
    "https://docker.1ms.run",
    "https://docker.m.daocloud.io"
  ]
}
sudo systemctl daemon-reloadsudo systemctl restart docker
```
