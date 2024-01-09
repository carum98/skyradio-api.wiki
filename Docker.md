The project has 3 environments with Docker (development, production and testing).

To facilitate the use of any of these 3 environments it is recommended to use ./bash.sh:

`./run.sh --dev` `./run.sh --prod` `./run.sh --test`

***

The production image is optimized to use the least space possible, to build this production image run:
```bash 
docker build -t <name-container> -f ./docker/Dockerfile.prod .
```
This image only contain the production dependencies and compiled code (JS).