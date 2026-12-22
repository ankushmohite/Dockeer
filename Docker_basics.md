# Docker – Interview Notes

## 1. What is Docker?

**Interview Answer:**

Docker is contanrisation tool. So basically container is a package of application code, dependencied and libraries that need to run the application. So we run this application on any env. There is no need to run configure and build application in diff. env.

## 2. What is Docker Compose?

**Interview Answer:**

Docker Compose is a tool used to manage and run multiple Docker containers together using a single YAML file called docker-compose.yml.

## 3. Docker Workflow

When developer will write the code and make a necessary file for the application. After that we write a Dockerfile, some of the docker instruction we write in dockerfile. such as FROM, RUN, COPY, CMD, ENTRYPOINT.

We build Dockerfile to create a Docker image, so when we run docker iamge to get docker container.

## 4. Why We Use Docker?

It resolve the problem of code. the code is working on one system but not working on other system. So with the help of docker we build the application code and create a container on one system. so this container we can run in any system. there is no need to configue and build application on diff. system.

## 5. Docker Daemon

Docker daemon run on host. It is responsible for running container and managing services.

## 6. How to Check Memory and CPU Usage?

Will show memory use and CPU use of running container.

**Command:**

docker stats ID

## 7. How to Change Container Name?

**Command:**

docker rename ID newname



FROM: We can specify base image in from statemant.

RUN: Executes commands while building the Docker image.

COPY: Copies files from the local machine into the Docker image.

ADD: It is similar to COPY but incase of extract local .tar files and
download files from URL.

EXPORT: To specify port no.

WORKDIR: To setup working directory inside docker container.

CMD: CMD command can overwrite by passing the parameter by docker run
CLI command. If we put Hello Docker in CMD, but I want to replace it
with Hello World, instead of changing the CMD instruction inside the
Dockerfile, we can pass the new command using docker run. CMD is
replaced by the new command.

ENTRYPOINT: ENTRYPOINT same as that of CMD but can not overwride by
ENTRYPOINT. ENTRYPOINT remains the main command, and Docker is passed as
an additional argument.

FROM ubuntu ENTRYPOINT ("echo", "Hello")

docker run entrypoint-demo Docker

output. Hello Docker.


## Docker Network: 
multiple container running on Ec2 instance. They are
isolate from each other. So docker network nething but the communication
channer between multiple container.

## Types of Docker Network:

Bridge: It is a default bridge network. Container can communicate using
internal IP adress. Host: Container uses the host machine's network
directly. None: Container has no network connectivity. Overlay: If you
want to require communication between two docker host. Macvlan: Assigns
a separate MAC address and network identity to a container. docker
network create network name docker network ls docker network inspect.
