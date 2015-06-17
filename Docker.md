# Docker

```
cd docker-linkedout 
docker build -t phony/intranet .
docker run -a stdin -a stdout -i -t -p 5000:5000 phony/intranet /bin/bash
docker run -p 5000:5000 phony/intranet
docker exec -i -t adbf75b301e1 /bin/bash
```

## SSH
```
docker run -d -p 2222:22 -e ROOT_PASS="mypass" tutum/debian:jessie
```