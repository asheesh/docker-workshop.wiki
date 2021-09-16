Welcome to the docker-workshop wiki!
# What is Dockerfile

***
A Dockerfile is a text document used to indicate to Docker a base image, the Docker settings you need, and a list of commands you would like to have executed to prepare and start your new container.

* It describes step-by-step instructions of all the commands you need to run to assemble a Docker Image.
* The docker build command processes this file generating a Docker Image in your Local Image Cache, which you can then start up using the docker run command, or push to a permanent Image Repository.

## Let's Write Our Own Dockerfile 
We will build a java based Dockerfile. we will be using this repo for our java application https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git checkout to salary-update and go to salaryv2 folder and create a Dockerfile given below

# Dockerfile
```
FROM maven:3.3-jdk-8
MAINTAINER asheesh.gupta@opstree.com
COPY . /usr/src/mymaven/
WORKDIR /usr/src/mymaven/
RUN mvn clean install
RUN mvn clean package
EXPOSE 8080
ENTRYPOINT [ "java", "-jar", "target/salary-0.0.1-SNAPSHOT.jar" ]
```
### to build the image from Dockerfile run the following command
```
docker build -t springapp:v1 Dockerfile .
```


FROM:- The FROM instruction initializes a new build stage and sets the Base Image for subsequent instructions. As such, a valid Dockerfile must start with a FROM instruction

MAINTAINER:- The MAINTAINER instruction sets the Author field of the generated images. The LABEL instruction is a much more flexible version of this and you should use it instead, as it enables setting any metadata you require and can be viewed easily, for example with docker inspect. To set a label corresponding to the MAINTAINER field you could use:

COPY:- The COPY instruction copies new files or directories from <src> and adds them to the filesystem of the container at the path <dest>.

WORKDIR:- The WORKDIR instruction sets the working directory for any RUN, CMD, ENTRYPOINT, COPY and ADD instructions that follow it in the Dockerfile. If the WORKDIR doesn’t exist, it will be created even if it’s not used in any subsequent Dockerfile instruction.

RUN:- Specify commands to make changes to your Image and subsequently the Containers started from this Image. This includes updating packages, installing software, adding users, creating an initial database, setting up certificates, etc. These are the commands you would run at the command line to install and configure your application. This is one of the most important dockerfile directives

EXPOSE:- The EXPOSE instruction informs Docker that the container listens on the specified network ports at runtime. You can specify whether the port listens on TCP or UDP, and the default is TCP if the protocol is not specified.

ENTRYPOINT:- An ENTRYPOINT allows you to configure a container that will run as an executable.




