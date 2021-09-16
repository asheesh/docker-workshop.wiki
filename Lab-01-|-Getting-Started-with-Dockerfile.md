Welcome to the docker-workshop wiki!
# What is Dockerfile

***
A Dockerfile is a text document used to indicate to Docker a base image, the Docker settings you need, and a list of commands you would like to have executed to prepare and start your new container.

* It describes step-by-step instructions of all the commands you need to run to assemble a Docker Image.
* The docker build command processes this file generating a Docker Image in your Local Image Cache, which you can then start up using the docker run command, or push to a permanent Image Repository.

## Let's Write Our Own Dockerfile 
We will build a java based Dockerfile. we will be using this repo for our java application https://github.com/opstree/spring3hibernate.git

# Dockerfile
```
FROM maven:3.3-jdk-8
MAINTANER asheesh.gupta@opstree.com
COPY . /usr/src/mymaven/
WORKDIR /usr/src/mymaven/
RUN mvn clean install
RUN mvn clean package
EXPOSE 8080
ENTRYPOINT [ "java", "-jar", "spring3HibernateApp.war" ]
```
