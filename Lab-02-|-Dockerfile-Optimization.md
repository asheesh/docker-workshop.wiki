# Lets Start Optimizing Our Dockerfile
 In Previous lab we have created a Dockerfile which serve our purpose of crating image 

Optimize Dockerfile

```
FROM maven:3.3-jdk-8
MAINTAINER asheesh.gupta@opstree.com
WORKDIR /usr/src/mymaven/
COPY . .
RUN mvn clean install \
&& mvn clean package
EXPOSE 8080
ENTRYPOINT [ "java" ]
CMD [ "-jar", "target/salary-0.0.1-SNAPSHOT.jar" ]
```
### But its not fully optimized according to the best practises that we discussed in our presentation so we want you to optimize it and show us
