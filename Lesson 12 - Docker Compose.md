Running a Docker container, but running multiple container an be a hassle, require you to keep track of each container manually.

Fortunately, there's a better way: [Docker Compose](https://docs.docker.com/compose/intro/compose-application-model/). Compose lets us describe a multi-container application, along with its networking, storage, and configuration, in a single YAML file. We can spin up the whole stack or tear it all down with one `docker compose` command.
#### Services
Docker Compose refer to things that run in a given stack as `services`. That's basically mean each **container** that we run will be represented by a service. Here's a basic example:
```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html
  cache:
    image: redis
```

This declares two services, `web` and `cache`. The `web` uses nginx image for its container, and the `cache` service uses Redis. We wouldn't need a `Dockerfile` for either of those.

`web` also has a port mapping, `8080:80`, which means that `localhost:8080` on our local machine will forward to port `80` in the nginx container. And there's a volume mapping, which takes `index.html` in the same directory as the `compose.yaml` file (`./`) and makes it default `index.html` that nginx responds with.

Once you have everything defined in `compose.yaml`, you can launch it by running `docker compose up`. It'll download or build the container images and run them with whatever config values you set, like `ports` and `volumes`.
```sh
docker compose up
```
You will notice that using `CTRL + C` will stopped all the services that are running. To stop that use detach mode:
```sh
docker compose up -d
```
If you installed Docker using Docker Desktop then you should already have compose installed already. To verify:
```sh
docker compose version
```
If not installed check out [this](https://docs.docker.com/compose/install/linux/#install-using-the-repository)

#### Default Network
Docker Compose can it automatically creates a bridge network linking all the services in an applications. This is called the default network.

Services communicate with each other by name, not by IP. For example, we have a caddy load balancer with 2 caddy servers, each caddy servers are named caddy1 and caddy2 then we would define something like this in Caddyfile:
```
:80

reverse_proxy caddy1:80 caddy2:80 {
  lb_policy round_robin
}
```
For `compose.yaml` we would declare them like this:
```yaml
services:
  caddy1:
    image: caddy
    volumes:
      - ./index1.html:/usr/share/caddy/index.html
  caddy2:
    image: caddy
    volumes:
      - ./index2.html:/usr/share/caddy/index.html
  load-balancer:
    image: caddy
    ports:
      - "8880:80"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
```
Notice that both caddy server doesn't have port mapping and only load balancer have it. That's because load balancer can access them inside docker default network and distribute traffic between them.
#### Compose Projects
There are many different words to defined "compose" like "applications" and "stack", But Docker Compose's official term for this is a **project**

Compose groups all the containers, networks, and volumes from a `compose.yaml` file into a project, which is named after its directory by default. For example, the directory named `caddy-compose` will get compose project to name it the same.

This command lists the running containers for this project, along with their status and published ports:
```sh
docker compose ps
```
Unlike `docker ps`, which shows every running container on your machine, `docker compose ps` filters down to just the services defined in the current `compose.yaml`

You can also list every active Compose project across your machine from any directory, use this:
```sh
docker compose ls
```
#### Logs
Running a project in detached mode is convenient because you don't have to hold a terminal session hostage to it. The downside is that you won't necessarily see what's happening inside the containers. But there's an easy solution:
```sh
docker compose logs
```
It's prints the entire terminal output of all services in the current project, in one combined text dump. Each line is prefixed with the name of the service that generated it. Still, it can be a lots to deal with at once.

But if you add the name of  a service, you can view the logs of that service only:
```sh
docker compose logs caddy1
```
Even one service can generate tons of logs lines, especially if it's been running for a while. Sometimes you might just want to look at what's happened in a container recently. For example, an HTTP request failed with a `500` code.

You can tell `docker compose logs` to give you the last N log items by adding `-n` flag
```sh
docker compose logs -n 20
docker compose logs -n 20 caddy1
```

To have timestamps, use `-t` flag
```sh
docker compose logs -n 20 -t
```

Another great feature is `follow mode`, which attaches your terminal to the log steam and keeps it open to you can watch events as they happen. Just add `-f` flag:
```sh
docker compose logs -f
docker compose logs -f caddy1
```
#### Stop vs Down
Compose give you two ways to shut down a running project: `docker compose stop` and `docker compose down`. They both sound similar, but they leave different things behind.
##### docker compose stop
it stops all running containers in the current project, **without removing them** and without touching the default network.

This work just like `docker stop` and it's also what happens when you hit `Ctrl + C` while running `docker compose up` in non-detached mode.

Stopped containers disappear from `docker compose ps`, but they still show up in `docker compose ps -a` with an `Exited` status, and you can bring them back up again with `docker compose start` or `docker compose up`.

##### docker compose down
This goes further by stops and removes the projects containers, and delete auto-created default network

Use `down` when you're done with a project or want a clean state. The next time you run `docker compose up -d`, Compose recreates the containers and default network fresh from `compose.yaml`.

> **Note**
> Neither `stop` or `down` removes pulled images or touches files on you host machine. You `compose.yaml` or any files from host machine stay where they are.
#### Building Images
When you want to run your own project, you'll need to build it and Compose will handles this with `build` key. In the common scenario where you have a single `Dockerfile` in the same directory as `compose.yaml`, you just point `build` at `.`:
```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
  cache:
    image: redis
```
When running `docker compose up -d`, Compose builds the `api` image from the local `Dockerfile`. pulls any pre-built images like `redis` from a registry, and starts everything together.

#### Environment Variables
One advantage of letting Compose build and run your images is that `compose.yaml` gives you a clean place to declare runtime environment variables:
```yaml
services:
  api:
	build: .
	environment:
	  PORT: "8080"
	  LOG_LEVEL: debug
```
If you hardcode configuration in a `Dockerfile`, you need to rebuild the image every time a value changes.

Declaring env vars in `compose.yaml` is better to setup: config is easy to track, when you change a variable and rerun `docker compose up -d`, Compose recreates the container with the new config without rebuilding the image.

> If a `Dockerfile` sets an `ENV` value and `compose.yaml` sets the same one under `environment`, Compose will override that value.

##### Environment Files
You definitely don't want secrets like API keys and database passwords in your `Dockerfile` or `compose.yaml`, since these files live in version control. Instead, you can put secrets in a gitignored `.env` file and load them into a Compose service with `env_file`:
```yaml
services:
  api:
    build: .
    environment:
      PORT: "8080"
      LOG_LEVEL: debug
    # A gitignored file for API keys etc.
    env_file: .env
```
#### Named Volumes
```yaml
services:
  load-balancer:
    image: caddy
    ports:
      - "8880:80"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
```
In this `compose.yaml`, we used **bind mounts**, mapping files that live on the host system directly into paths inside a container, saved in version control next to `compose.yaml`. Every time `load-balancer` starts, it reads the local config file.

Though bind mounts isn't the best fit. When a service like DB records or blog posts, It's usually better to let Docker handle the storage with a **named volume**.

To configure a named volume in `compose.yaml`, you need to declare the volume in a top-level `volumes` section and mounting it inside the service that uses it.

```yaml
services:
  db:
    image: postgres
    volumes:
      - pg-data:/var/lib/postgresql/data

volumes:
  pg-data:
```
Looking at the example, the `volumes` block declares `pg-data`. It doesn't specify anything else because we don't need extra config, we're just telling Compose to create the volume if it doesn't exist (or reuse it if it does). Then the `db` service mount `pg-data` into Postgres data directory.

> Running `docker compose stop` and `docker compoe down` does not remove named volumes. Containers are meant to be ephemeral, created and destroyed as needed.

#### Cleanup
As we mention above when running `docker compose down`, it still keep named volume for a good reason. When you want to do a deep cleanup that removes volumes too, pass the `--volumes` or `-v` flag:
```sh
docker compose down --volumes
```
```sh
docker compose down -v
```
This flag will tells Compose to delete any named volumes declared in the top-level `volumes` block of `compose.yaml`.

#### System-level pruning
Over time, Docker  start leaving stuff across all the projects you work on. Below are the main system-level pruning commands worth knowing. Use any of these with great care.

- [`docker system prune`](https://docs.docker.com/reference/cli/docker/system/prune/): Removes all stopped containers, unused networks, dangling images (with a `<none>` tag) left behind by rebuilds, and dangling build cache. This leaves tagged images and all volumes.
- `docker system prune -a`: Same as the above, plus **all unused images** (even tagged ones) and all unused build cache. This still doesn't touch volumes.
- `docker system prune --volumes`: Same as default `system prune`, plus unused **anonymous** volumes. (Unlike `docker compose down --volumes`, this leaves named volumes alone.)
- [`docker volume prune`](https://docs.docker.com/reference/cli/docker/volume/prune/): Removes only unused anonymous volumes.
- `docker volume prune -a`: Removes _all_ unused volumes, whether named or anonymous.