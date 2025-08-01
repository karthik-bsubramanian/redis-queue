## start redis using docker

```bash
docker run --name my-redis -d -p 6379:6379 redis
```

Connect to it using 

```bash
docker exec -it container_id /bin/bash

redis-cli
```

add this line of code to ``worker/index.ts`` Processsubmission to convert queue into a pub-sub

```bash
    client.publish("problem_done", JSON.stringify({ problemId, status: "TLE" }));
```

Try subscribing to the problem from the redis-cli
```bash
SUBSCRIBE problem_done
```