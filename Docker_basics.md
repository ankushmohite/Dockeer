1. What is Docker?

Interview Answer:
Docker is contanrisation tool.
So basically container is a package of application code, dependencied and libraries that need to run the application.
So we run this application on any env.
There is no need to run configure and build application in diff. env.

2. What is Docker Compose?
Interview Answer:

Docker Compose is a tool used to manage and run multiple Docker containers together using a single YAML file called docker-compose.yml.

Docker Workflow:
when developer will write the code and make a necessary file for the application.
After that we write a Dockerfile, some of the docker instruction we write in dockerfile.
such as FROM, RUN, COPY, CMD, ENTRYPOINT.
We build Dockerfile to create a Docker image, so when we run docker iamge to get docker container.


Why we use docker.

It resolve the problem of code. the code is working on one system but not working on other system.
So with the help of docker we build the application code and create a container on one system. so this container we can run in any system.
there is no need to configue and build application on diff. system.

Docker Daemon:
Docker daemon run on host. It is responsible for running container  and managing services.

Will show memory use and CPU use of running container.
docker stats ID.

How to change container name.
docker rename ID newname.

