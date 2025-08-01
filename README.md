## start redis using docker

```bash
docker run --name my-redis -d -p 6379:6379 redis
```

Connect to it using 

```bash
docker exec -it container_id /bin/bash

redis-cli
```