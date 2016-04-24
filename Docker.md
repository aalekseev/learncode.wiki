
`docker-compose up -d` - in dir where docker-compose.yaml is. Starts docker

`docker ps` lists all running docker containers

## docker-compose.yaml for django

    postgres:
      restart: always
      image: postgres:latest
      volumes_from:
        - data
      ports:
        - "5432:5432"

    data:
      restart: always
      image: postgres:latest
      volumes:
        - /var/lib/postgresql
      command: "true"

    redis:
      restart: always
      image: redis:latest
      ports:
        - "6379:6379"

## Dockerfile

    FROM django:onbuild

## Build container

`docker build -t container_name path_to_docker_file`

`192.168.99.100:8000`
