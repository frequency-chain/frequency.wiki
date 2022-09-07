## Local Docker Registry

### Run as a Process

```sh
docker run --rm -ti -p 5000:5000 --name registry registry:2
```

### Run as Daemon

Start container in the background:

```sh
docker run -d -p 5000:5000 --name registry registry:2
```

Stop container and remove all data:

```sh
docker container stop registry && docker container rm -v registry
```

References:
- [Docker Registry on Docker Docs](https://docs.docker.com/registry/)