# Developing and Testing an Asynchronous API with FastAPI and Pytest

My capstone app for the DevOps roadmap. Copied from
[testdrivenio/fastapi-crud-async](https://github.com/testdrivenio/fastapi-crud-async) (MIT).
I removed the original Dockerfile and docker-compose.yml to write my own.

## Want to learn how to build this?

Check out the [post](https://testdriven.io/blog/fastapi-crud).

## Run locally with Docker

No Compose yet. Two containers are on one user-defined network, database data is in a named volume.

1. Create the network and the volume:

```sh
docker network create capstone-net
docker volume create pgdata
```

2. Start PostgreSQL. Put your password in single quotes:

```sh
docker run -d --name db --network capstone-net \
  -e POSTGRES_PASSWORD='<password>' \
  -e POSTGRES_DB=capstone \
  -v pgdata:/var/lib/postgresql/data \
  -p 127.0.0.1:5432:5432 \
  postgres:17-alpine
```

`-p` is only needed if you want to reach the database from the host. The API reaches it over `capstone-net`.

3. Build the API image (Dockerfile is in `src/`):

```sh
docker build -t capstone-api ./src
```

4. Start the API. The host in `DATABASE_URL` is `db`, which is the container name. Docker DNS is on the network that resolves it:

```sh
docker run -d --name api --network capstone-net \
  -e DATABASE_URL='postgresql://postgres:<password>@db:5432/capstone' \
  -p 127.0.0.1:8000:8000 \
  capstone-api
```

5. Test:

```sh
curl localhost:8000/ping
curl -X POST localhost:8000/notes/ -H 'Content-Type: application/json' \
  -d '{"title":"first","description":"hello"}'
curl localhost:8000/notes/
```

Routes:

1. [http://localhost:8000/ping](http://localhost:8000/ping)
1. [http://localhost:8000/docs](http://localhost:8000/docs)
1. [http://localhost:8000/notes/](http://localhost:8000/notes/)

Notes are kept in the `pgdata` volume, so `docker rm -f api db` does not delete them.
After a restart: `docker start db api`.

