Up containers
```bash
docker compose -f docker-compose.yml -f docker/docker-compose.prod.yml -f docker-compose.override.yml --env-file .env up -d
```

Connect to api container
```bash
docker exec -t -i skyradio-api sh
```

Run migrations inside container
```bash
node -e "require('./src/core/migrations.core.js').init()"
```