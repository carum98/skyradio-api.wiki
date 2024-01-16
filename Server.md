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

Download file from server
```bash
scp root@64.23.164.198:~/api/backup_0.0.1_2024-01-15.sql ~/Downloads
```