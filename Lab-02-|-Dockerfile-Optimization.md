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
This is the Dockerfile that will do our of creating an image. But we want you all to create an optimized Dockerfile from the above file what we have learned in the presentation now

Do share your optimized Dockerfile on the Linkedin workshop group 

*Happy Learning