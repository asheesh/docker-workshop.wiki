# Multi-Stage Builds

Multi-stage builds are a method of organizing a Dockerfile to minimize the size of the final container, improve run time performance, allow for better organization of Docker commands and files, and provide a standardized method of running build actions. A multi-stage build is done by creating different sections of a Dockerfile, each referencing a different base image. This allows a multi-stage build to fulfill a function previously filled by using multiple docker files, copying files between containers, or running different pipelines.

***


# Multistage Dockerfile
With multi-stage builds, you use multiple FROM statements in your Dockerfile. Each FROM instruction can use a different base, and each of them begins a new stage of the build. You can selectively copy artifacts from one stage to another, leaving behind everything you don’t want in the final image. we are using the same application for our multistage Dockerfile i.e salaryv2
clone this repo URL:- https://github.com/OT-TRAINING/DevOps_OT-micro_Training.git 
then git checkout to salary-update and cd to salaryv2 and create the Dockerfile there
***

```
FROM maven:3.3-jdk-8 AS BASE_IMAGE
MAINTAINER asheesh.gupta@opstree.com
WORKDIR /usr/src/mymaven/
COPY . .
RUN mvn clean install \
&& mvn clean package

FROM openjdk:8-jre
WORKDIR /usr/src/mymaven
COPY --from=BASE_IMAGE /usr/src/mymaven/target/salary-0.0.1-SNAPSHOT.jar .
EXPOSE 8080
ENTRYPOINT [ "java" ]
CMD [ "-jar", "salary-0.0.1-SNAPSHOT.jar" ]
```

If we see this multistage Dockerfile it is more optimized than the previous Dockerfile but still, it needs to be modified according to the best practices and we want you all to do it and enjoy the learning process 

Happy Learning