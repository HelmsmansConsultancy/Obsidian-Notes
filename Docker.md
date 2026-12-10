

- Install Docker:
	- Finish Docker refresher https://www.udemy.com/course/docker-kubernetes-the-practical-guide/
	- Udemy study: https://www.udemy.com/course/docker-mastery/
- Exminate [[Docker Exams]]

Docker image / Docker registry / Docker container
Build / Ship / Run

Docker Concepts:
	- Images creation
	- Container managment and security
	- Networking
	- Volumes

Docker Desktop vs Docker Server


Containers Run (Open Container Initiative):
	- Locally
	- Server
	- PAAS

![[Screenshot 2026-12-09 at 18.01.32.png]]

Docker on MacOS:
- Manage he amount of resources in the Docker Desktop application
- How to use Containers

>docker version
> docker info
>docker
Will display a list of docker commands: common commands / manage command

Common commands:
- run
- exec
- ps
- build
- bake
- pull
- push
- images
- login
- logout
- search
- version
- info

Manage commands:
- agent*
- ai*
- builder
- buildx*
- compose*
- container
- context
- debug*
- desktop*
- dhi*
- extension*
- image
- init*
- manifest
- mcp*
- model*
- network
- offload*
- pass*
- plugin
- scout*
- system
- volume

> docker run -d --publish 80:80 nginx
> docker container run --detach --publish 80:80 nginx

Docker start vs docker run
	Run allways creates a new container, start restart an exiting continer

>docker container log <container_id>
>docker container rm -f <container_id>

>docker container run
	1. look for image locally
	2. downloads if not local
	3. creates the container
	4. runs the container which creates and uses a new layer
	5. give the IP in the private network
	6. -- Publish open the port 80 and connects to container port 80
	7. start with the CMD command of the Dockerfile













