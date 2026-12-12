### Dockerfiles
Docker isn't only useful to run other people's software but it's really a great way to build and package our own software. Normally we would use both ways, using other's images for services like database, logging, server management,... and build images for our own applications.

Docker images are built from Docekrfiles. a Dockerfile is just a text file that contains commands needed to assemble an image. It run commands from top to bottom, kinda like shell script.

Instead of manually installing dependencies on servers and making updates manually, we can check a Dockerfile into source contro and build it automatically.

Let's try to create our first Dockerfiles.

1. Create a file called `Dockerfile` in your working directory.
2. Inside the Dockerfile add these lines of text:
```Dockerfile
# Use a lightweight debian os
# as the base image
FROM debian:stable-slim

# execute the 'echo "hello world"'
# command when the container runs
CMD ["echo", "hello world"]
```
3. Build a new image from the Dockerfile and call it `hello-world`
```sh
docker build . -t hello-world:latest
```
4. Run your image in a new container
```sh
docker run hello-world
```
If all went well, you'll see "hello world" printed to the terminal.

#### Building a Server in Go
We now know how to build a very simple image from scratch, let's get a bit more real-world. Before we Dockerize anything, we'll first need to build and run a server without a container.

First [install Go](https://go.dev/doc/install) and check that running `go version` works in your teminal.
If you're on Linux machine use package manager like `apt`, `dnf` or `pacman` based on your Linux Distro.

Next, in your working directory, create a new file named `main.go` and add this code:
```go
package main

import (
	"fmt"
	"log"
	"net/http"
	"time"
)

func main() {
	m := http.NewServeMux()

	m.HandleFunc("/", handlePage)

	const port = "8010"
	srv := http.Server{
		Handler:      m,
		Addr:         ":" + port,
		WriteTimeout: 30 * time.Second,
		ReadTimeout:  30 * time.Second,
	}

	// this blocks forever, until the server
	// has an unrecoverable error
	fmt.Println("server started on", port)
	err := srv.ListenAndServe()
	log.Fatal(err)
}

func handlePage(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "text/html")
	w.WriteHeader(200)
	const page = `<html>
<head></head>
<body>
	<p> Hello from Docker! I'm a Go server. </p>
</body>
</html>
`
	w.Write([]byte(page))
}
```

Run `go mod init goserver` then build the server using `go build`. This will init the go project and build a standalone binary file in your current directory.

After finish building, run the server `./goserver` (where `goserver` is the name of the built binary, by default it's the same as your project's directory)

Make sure you can hit your server endpoint either in a browser or with `curl`. it should be available on `localhost:8010`

#### Dockerizing the Server
Now that you know how to run your server manually, let's try run it in Docker.

1. Create a `Dockerfile` in the root of your server. We'll use a simple light Debian Linux OS
```Dockerfile
FROM debian:stable-slim
```
2. Add a `COPY` command on the next part of your `Dockerfile`. In this case of a simple compiled Go server, all we need is the compiled program itself.
```Dockerfile
# COPY source destination
COPY goserver /bin/goserver
```
You'll need to replace the `source` if the name of your server executable is different.
3. Add a `CMD` command as the last line in the `Dockerfile`. This automatically starts the server process in the container when we run it.
```Dockerfile
CMD ["/bin/goserver"]
```
4. Build the Dockerfile into an image.
```sh
docker build . -t goserver:latest
```
5. Start a new container from the image. Be sure to forward the ports from your host machine.
```sh
docker run -p 8010:8010 goserver
```
If you get an `exec format error`, it's likely that you built the go server in your local architecture, but you're trying to run it on a Linux OS! To fix this, rebuild the binary and Dockerfile with these environment variables:

`GOOS=linux GOARCH=amd64 go build`

6. You should be able to access your server from browser just like before.

### Publish
When we built a images and want to share with other people's, we can use [Docker Hub](https://hub.docker.com/) to publish and people can pull image from it.

Docker Hub is  the official cloud service for storing and sharing Docker images. We call these kinds of services "registries". Other popular alternative are:
- [AWS ECR](https://aws.amazon.com/ecr/)
- [GCP Artifact Registry](https://cloud.google.com/artifact-registry/docs)
- [Github Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [Harbor](https://goharbor.io/)
- [Azure ACR](https://azure.microsoft.com/en-au/products/container-registry/)

First rebuild the image. You'll need to use a name that corresponds to your namespace on Docker Hub. Swap out `USERNAME` for your lowercase Docker Hub username
```sh
docker build . -t USERNAME/goserver
```
Run the image to see if it work
```sh
docker run -p 8010:8010 USERNAME/goserver
```
Push the image to Docker Hub
```sh
docker push USERNAME/goserver
```
Note: If you only install Docker Engine without the Desktop applications, you'll need to use `docker login` to signin.

#### Delete and Pull
Let's delete our local copy of the image, then pull it back down from Docker Hub. Just like Github, the nice thing about having images in the cloud is that if something happens to your computer, or you're working on another machine, you can always pull down your images.

Remove your local `USERNAME/goserver` image:
```sh
doceker image rm USERNAME/goserver
```
Pull it back down from Docker Hub
```sh
docker pull USERNAME/goserver
```
Run it to make sure it works
```sh
docker run -p 8010:8010 USERNAME/goserver
```

#### Tags
Normally when publishing new version of an image we will have to include tags, but docker will use `latest` if we don't specify one.
The most common way to use tags is [semantic versioning](https://semver.org/) like `0.1.0`, `0.2.0`, etc.

You can specify tags when building image:
```sh
docker build . -t USERNAME/goserver:0.2.0
```
push and pull will also be the same

When you push new image with tag, you'll see the old version is tagged `latest`. Turn out, the `latest` tag doesn't always indicate that a specific tag is the latest version of an image.

You can use this to also update new image version that include latest tag
```sh
docker build -t USERNAME/goserver:1.0.0 -t USERNAME/goserver:latset .
docker push USERNAME/goserver --all-tags
```

When running production applications, you should avoid using `latest` tags as much as possible. Instead use specific version that is stable to minimize breaking changes that are on `latest` version. Well if your applications doesn't use semantic versioning then latest can still work normally.

The Deployment Process

1. The developer (you) writes some new code
2. The developer commits the code to Git
3. The developer pushes a new branch to GitHub
4. The developer opens a pull request to the main branch
5. A teammate reviews the PR and approves it (if it looks good)
6. The developer merges the pull request
7. Upon merging, an automated script, perhaps a GitHub action, is started
8. The script builds the code (if it's a compiled language)
9. The script builds a new docker image with the latest program
10. The script pushes the new image to Docker Hub
11. The server that runs the containers, perhaps a Kubernetes cluster, is told there is a new version
12. The k8s cluster pulls down the latest image
13. The k8s cluster shuts down old containers as it spins up new containers of the latest image

This is one of examples of how a normal process of development would. Not every development will go like, it can be different tech stack.