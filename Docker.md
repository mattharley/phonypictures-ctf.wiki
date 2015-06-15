# Docker

```
cd docker-linkedout 
docker build -t mattharley/linkedout .
docker run -a stdin -a stdout -i -t -p 5000:5000 mattharley/linkedout /bin/bash
docker run -p 5000:5000 mattharley/linkedout
docker exec -i -t adbf75b301e1 /bin/bash
```