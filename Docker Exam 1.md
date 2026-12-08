
https://www.udemy.com/course/draft/5579182


Dock swarm add worker:
> `docker swarm join-token worker` on the manager, then run the given command on the worker node; Schedule a cron job to run `docker swarm unlock-key --rotate` weekly.

Dockerfile with python:
> FROM python:3.9-alpine
> WORKDIR /app
> COPY my_app/ .
> RUN pip install Flask
> CMD python app.py

By default NOT enabled:
Rootless mode

If scan fails in DTR:
Revise the Dockerfile and rebuild the image

Namespaces:
Namespaces isolate the container's network, filesystem, and process tree.

UCP (Universal Control Plane) controllers use:
HTTPS traffic with mutual TLS authentication.

Add the users to the `docker` group. -> Correct. Adding users to the `docker` group allows them to execute Docker commands without needing `root` access.

Add a constraint to service:
> docker service update --constraint 'node.labels.role == frontend' web-service

One of the services is a REST API that must be accessible from the Internet, while all other services should only communicate within the cluster. You decide to create a custom overlay network and an ingress network.
Create a custom overlay network and attach all services, including the REST API, to this network. Then, publish the REST API port on the ingress network.

The application should be accessible internally within the cluster but not from outside the cluster, in Kuvernetes:
ClusterIP

Application containers are isolated from the external network but still able to connect to certain external resources. They've requested that you create a bridge network for this purpose. What should you do to create a bridge network that isolates containers from the external network but still allows access to specific external resources?
Create the network with `--internal` flag and manually update `iptables`

You're managing a Docker Swarm with services that need to communicate with an external, legacy database. The legacy database is not containerized and runs on a separate server.
Use a Docker Swarm Overlay Network with encryption enabled

Which Dockerfile instruction should be used to set environment variables in an image that will be available to containers running from that image?
ENV

Use `docker swarm join-token manager` for new managers, `docker swarm join-token worker` for new workers, and set up a `cron` job to run `docker swarm unlock-key` to back up the unlock key

In "host" mode, each node in the swarm will have its own independent load balancer.

You have deployed a multi-container Docker application using a `docker-compose.yaml` file. The application is running perfectly, but you now need to connect the containers to an external database.
`macvlan` networking mode














