&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)[Step to Build an Image from our Fat jar(jar+Libraries) using Spotify Plugin](#step-to-build-an-image-from-our-fat-jarjarlibraries-using-spotify-plugin)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)[Spotify Plugin - Steps to Build a image for a WAR file using Docker File & Spotify Plugin](#steps-to-build-a-image-for-a-war-file-using-docker-file-and-spotify-plugin)<br>
### Step to Build an Image from our Fat jar(jar+Libraries) using Spotify Plugin:
|Steps|Usage|Command|
|-----|-----|-------|
|Step1|Create a DockerFile without any Extension||
|Step2|BaseImage is specified|FROM openjdk:8-jdk-alpine|
|Step2.1|Exposing the Container Port to 8080.This is the port number used within Docker.|EXPOSE 8080|
|Step3|Adding our jar/war to BaseImage with a customizedname|ADD target/hello-world-rest-api.jar renamed-hello-world-rest-api.jar |
|Step4|Adding the Executable command to run our jar and save the DockerFile|ENTRYPOINT ["sh","-c","java -jar renamed-hello-world-rest-api.jar"]|
|Step5|Add the following Maven plugin to pom.xml|\<plugin\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<groupId\>com.spotify\</groupId\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<artifactId\>dockerfile-maven-plugin\</artifactId\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<version\>1.4.10\</version\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<executions\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<execution\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<id\>default\</id\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<goals\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<goal\>build\</goal\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\</goals\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\</execution\><br>&nbsp;&nbsp;&nbsp;&nbsp;\</executions\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<configuration\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<repository\>repo/${project.name}\</repository\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<tag\>${project.version}\</tag\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<skipDockerInfo\>true\</skipDockerInfo\><br>&nbsp;&nbsp;&nbsp;&nbsp;\</configuration\><br>\</plugin\><br>|


### Steps to Build a image for a WAR file using Docker File and Spotify Plugin:<br>

|Steps|Usage|Command|
|-----|-----|-------|
|Step 0|Add the Spotify Maven Plugin to pom.xml|\<plugin\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<groupId\>com.spotify\</groupId\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<artifactId\>dockerfile-maven-plugin\</artifactId\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<version\>1.4.10\</version\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<executions\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<execution\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<id\>default\</id\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<goals\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<goal\>build\</goal\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\</goals\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\</execution\><br>&nbsp;&nbsp;&nbsp;&nbsp;\</executions\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<configuration\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<repository\>repo/${project.name}\</repository\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<tag\>${project.version}\</tag\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<skipDockerInfo\>true\</skipDockerInfo\><br>&nbsp;&nbsp;&nbsp;&nbsp;\</configuration\><br>\</plugin\><br>|
|Step1|Create a Docker File||
|Step2|BaseImage is specified,We need to mention WebServer here|FROM tomcat:8.0.51-jre8-alpine|
|Step3|Specify the Port number to run|EXPOSE 8080|
|Step 4|Delete the Previously Existing war file|RUN rm -rf /usr/local/tomcat/webapps/*|
|Step 5|copy the web war file to tomcat/webapps/ |COPY ./target/*.war /usr/local/tomcat/webapps/ROOT.war|
|Step 6|Command to start the Tomcat Server|CMD ["catalina.sh","run"]|