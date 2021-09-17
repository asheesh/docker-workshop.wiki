# Lets Start Optimizing Our Dockerfile
 In the previous lab, we have created a Dockerfile that serve our purpose of creating an image 

Now our goal is to optimize our Dockerfile

```
FROM ubuntu:latest
MAINTAINER asheesh.gupta@opstree.com
RUN apt update 
RUN apt install maven -y
RUN apt install net-tools
WORKDIR /usr/src/mymaven/
COPY . .
RUN mvn clean install 
RUN mvn clean package
EXPOSE 8080
ENTRYPOINT [ "java", "-jar", "target/salary-0.0.1-SNAPSHOT.jar" ]

```
 But its not fully optimized according to the best practices that we discussed in our presentation so we want you to further optimize the Dockerfile
