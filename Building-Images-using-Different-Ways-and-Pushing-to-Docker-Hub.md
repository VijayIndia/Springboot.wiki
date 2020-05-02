&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)[Building an Image from our Fat Jar (Jar+Libraries)(Manually)](#steps-to-build-an-image-from-our-jarjarlibrariesmanually)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)[Build an image from our Fat jar (Jar+Libraries)(through Docker File)](#steps-to-build-an-image-from-our-fat-jarjarlibrariesthrough-dockerfile)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)[Build an image from our Class files(Not Jar) and Libraries Separately (through Dockerfile) ](#steps-to-build-an-image-from-our-class-filesnot-jar-and-libraries-seperately-through-dockerfile)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv)Types of Plugin:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a)[Spotify Plugin - Build an Image from our Fat jar(jar+Libraries) using Spotify Plugin](#step-to-build-an-image-from-our-fat-jarjarlibraries-using-spotify-plugin)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b)[JIB Plugin - Steps to Build an image from our Class files(Not Jar) and Libraries Separately using JIB Plugin](#steps-to-build-an-image-from-our-class-filesnot-jar-and-libraries-separately-using-jib-plugin)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;c)[Fabric8 Plugin - Steps to Build an image using Fabric8 Plugin](#steps-to-build-an-image-using-fabric8-plugin)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;v)[Pushing Image to DockerHub](#pushing-image-to-dockerhub)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[a)Semi Automatic Method to Push to DockerHub](#asemi-automatic-method-to-push-to-dockerhub)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[b)Fully Automatic Method to Push to DockerHub](#bfully-automatic-method-to-push-to-dockerhub)

### Steps to Build an image from our jar(Jar+Libraries)(Manually):<br>
|Steps|Usage|Command|
|-----|------|-------|
|Step1|Build the Jar file using Maven Command|mvn clean package|
|Step2|Setup the prerequisite for running the Jar Ex: openjdk:8-jdk-alpine|docker run -dit openjdk:8-jdk-alpine<br>i)'openjdk:8-jdk-alpine' contains basic essentials to run jar |
|Step3|Copy the Jar file from machine into Jdk image|docker cp target/hello.jar containerId:/tmp|
|Step3.1|Store the Container containing our jar & jdk as an Image with startup command|docker commit ExecutableCommand containerId ImageName:tagName<br>**Ex:** docker commit --change='CMD ["java","-jar","/tmp/hello-world-rest-api.jar"]' 2b870af7fa4c firstimage:1.0  |
|Step4|Run the Jar|docker run -p 8123:8080 firstimage:1.0 |


### Steps to Build an image from our Fat jar(jar+Libraries)(through Dockerfile):<br>
|Steps|Usage|Command|
|-----|-----|-------|
|Step1|Create a DockerFile without any Extension||
|Step2|BaseImage is specified|FROM openjdk:8-jdk-alpine|
|Step2.1|Exposing the Container Port to 8080.This is the port number used within Docker.|EXPOSE 8080|
|Step3|Adding our jar/war to BaseImage with a customizedname|ADD target/hello-world-rest-api.jar renamed-hello-world-rest-api.jar |
|Step4|Adding the Executable command to run our jar and save the DockerFile|ENTRYPOINT ["sh","-c","java -jar renamed-hello-world-rest-api.jar"]|
|Step5|Run the following command in terminal|docker build -t ImageName:tagName . <br>**Ex:** docker build -t firstImage:1.0 .|

### Steps to Build an image from our Class files(Not Jar) and Libraries Seperately (through Dockerfile):<br> 
|Steps|Usage|Command|
|-----|-----|-------|
|Step0|Adding a Maven Dependency plugin to unpack the jar into Class files and Library files|\<plugin\>&nbsp;<br>&nbsp;\<groupId\>org.apache.maven.plugins\<\groupId\><br>&nbsp;\<artifactId\>maven-dependency-plugin\<\artifactId\><br>&nbsp;\<executions\><br>&nbsp;&nbsp;\<execution\><br>&nbsp;&nbsp;&nbsp;\<id\>unpack\<\id\><br>&nbsp;&nbsp;&nbsp;\<phase\>package\<\phase\><br>&nbsp;&nbsp;&nbsp;\<goals\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<goal\>unpack\<\goal\><br>&nbsp;&nbsp;&nbsp;\<\goals\><br>&nbsp;&nbsp;&nbsp;\<configuration\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<artifactItems\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<artifactItem\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<groupId\>${project.groupId}\<\groupId\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<artifactId\>${project.artifactId}\<\artifactId\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<version\>${project.version}\<\version\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<\artifactItem\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<\artifactItems\><br>&nbsp;&nbsp;&nbsp;\<\configuration\><br>&nbsp;&nbsp;\<\execution\><br>&nbsp;\<\executions\><br>\<\plugin\><br>|
|Step1|Create a DockerFile without any Extension||
|Step2|BaseImage is specified|FROM openjdk:8-jdk-alpine|
|Step2.1|Exposing the Container Port to 8080.This is the port number used within Docker.|EXPOSE 8080|
|Step3|Adding our Libraries to BaseImage |COPY target/dependency/BOOT-INF/lib /app/lib |
|Step3|Adding our META-INF to BaseImage  |COPY target/dependency/META-INF /app/META-INF |
|Step3|Adding our Classes to BaseImage |COPY target/dependency/BOOT-INF/classes /app    |
|Step4|Adding the Executable command to Add Libraries in classpath and provide MainClass file Name and run our Project and save the DockerFile|ENTRYPOINT [<br>"java",<br>"-cp","app:app/lib/*",//Setting ClassPath for Libraries<br> "com.in28minutes.rest.webservices.restfulwebservices.RestfulWebServicesApplication"<br>]|
|Step5|Run the following command in terminal|docker build -t ImageName:tagName . <br>**Ex:** docker build -t firstImage:1.0 .|
|Step 5.1|i)This is an Additional Step to optimize the query<br>ii)We can declare some Variables and use those variables inside the Docker file |ARG DEPENDENCY=target/dependency //Declaring Dependency Variable<br>COPY ${DEPENDENCY}/BOOT-INF/lib /app/lib //Using that Dependency Variable |


### Step to Build an Image from our Fat jar(jar+Libraries) using Spotify Plugin:
|Steps|Usage|Command|
|-----|-----|-------|
|Step1|Create a DockerFile without any Extension||
|Step2|BaseImage is specified|FROM openjdk:8-jdk-alpine|
|Step2.1|Exposing the Container Port to 8080.This is the port number used within Docker.|EXPOSE 8080|
|Step3|Adding our jar/war to BaseImage with a customizedname|ADD target/hello-world-rest-api.jar renamed-hello-world-rest-api.jar |
|Step4|Adding the Executable command to run our jar and save the DockerFile|ENTRYPOINT ["sh","-c","java -jar renamed-hello-world-rest-api.jar"]|
|Step5|Add the following Maven plugin to pom.xml|\<plugin\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<groupId\>com.spotify\</groupId\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<artifactId\>dockerfile-maven-plugin\</artifactId\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<version\>1.4.10\</version\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<executions\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<execution\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<id\>default\</id\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<goals\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<goal\>build\</goal\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\</goals\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\</execution\><br>&nbsp;&nbsp;&nbsp;&nbsp;\</executions\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<configuration\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<repository\>repo/${project.name}\</repository\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<tag\>${project.version}\</tag\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<skipDockerInfo\>true\</skipDockerInfo\><br>&nbsp;&nbsp;&nbsp;&nbsp;\</configuration\><br>\</plugin\><br>|

i)As we know that Docker Caches Building Mechanism <br>
ii)We update our Code often ,whereas as we don't update Libraries often <br>
iii)Also Library jars are heavy in size <br>
iv)So we are splitting Libraries and Jar into separate entities. <br>
 

### Steps to Build an image from our Class files(Not Jar) and Libraries Separately using JIB Plugin:<br>
&nbsp;&nbsp;&nbsp;&nbsp;1. There is no Docker file needed<br>2.It splits the Jar into class files and library files and creates the image <br> 

|Steps|Usage|Command|
|------|----|-------|
|Step 1|Add the JIB Plugin|\<plugin\><br>&nbsp;\<groupId\>com.google.cloud.tools\</groupId\><br>&nbsp;\<artifactId\>jib-maven-plugin\</artifactId\><br>&nbsp;\<version\>1.6.1\</version\><br>&nbsp;\<configuration\><br>&nbsp;&nbsp;\<container\><br>&nbsp;&nbsp;&nbsp;\<creationTime\>USE_CURRENT_TIMESTAMP\</creationTime\><br>&nbsp;&nbsp;\</container\><br>&nbsp;\</configuration\><br>&nbsp;\<executions\><br>&nbsp;&nbsp;\<execution\><br>&nbsp;&nbsp;&nbsp;\<phase\>package\</phase\><br>&nbsp;&nbsp;&nbsp;\<goals\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<goal\>dockerBuild\</goal\><br>&nbsp;&nbsp;&nbsp;\</goals\><br>&nbsp;&nbsp;\</execution\><br>&nbsp;\</executions\><br>\</plugin\><br>|
|Step 2|Customizing JIB Plugin|\<configuration\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<from\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<image\>openjdk:alpine\</image\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\</from\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<to\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<image\>in28min/${project.name}\</image\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<tags\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<tag\>${project.version}\</tag\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<tag\>latest\</tag\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\</tags\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\</to\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<container\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<jvmFlags\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<jvmFlag\>-Xms512m\</jvmFlag\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\</jvmFlags\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<mainClass\>com.in28minutes.rest.webservices.restfulwebservices.RestfulWebServicesApplication\</mainClass\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<ports\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<port\>8100\</port\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\</ports\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\</container\><br>\</configuration\><br>|

### Steps to Build an image using Fabric8 Plugin:<br>
&nbsp;&nbsp;&nbsp;&nbsp;i)It provides 2 options to define Configuration<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      a)Configuration Syntax while defining Fabric8 Plugin in pom.xml<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      b)DockerFile<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii)This is not much in use<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii)Refer the following article for Xml and Docker File Configuration:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://github.com/in28minutes/docker-crash-course/tree/master/01-hello-world-rest-api<br>

### Steps to Build a image for a WAR file using Docker File & Spotify Plugin:<br>

|Steps|Usage|Command|
|-----|-----|-------|
|Step 0|Add the Spotify Maven Plugin to pom.xml|\<plugin\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<groupId\>com.spotify\</groupId\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<artifactId\>dockerfile-maven-plugin\</artifactId\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<version\>1.4.10\</version\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<executions\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<execution\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<id\>default\</id\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<goals\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<goal\>build\</goal\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\</goals\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\</execution\><br>&nbsp;&nbsp;&nbsp;&nbsp;\</executions\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<configuration\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<repository\>repo/${project.name}\</repository\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<tag\>${project.version}\</tag\><br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\<skipDockerInfo\>true\</skipDockerInfo\><br>&nbsp;&nbsp;&nbsp;&nbsp;\</configuration\><br>\</plugin\><br>|
|Step1|Create a Docker File||
|Step2|BaseImage is specified,We need to mention WebServer here|FROM tomcat:8.0.51-jre8-alpine|
|Step3|Specify the Port number to run|EXPOSE 8080|
|Step 4|Delete the Previously Existing war file|RUN rm -rf /usr/local/tomcat/webapps/*|
|Step 5|copy the web war file to tomcat/webapps/ |COPY ./target/*.war /usr/local/tomcat/webapps/ROOT.war|
|Step 6|Command to start the Tomcat Server|CMD ["catalina.sh","run"]|

### Pushing Image to DockerHub:<br>
### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a)Semi Automatic Method to Push to DockerHub:<br>
|Steps|Usage|Command|
|-----|-----|-------|
|Step 1|Signup in DockerHub and get DockerId & Password||
|Step 2|In Spotify plugin,Configuration->Repository section<br>Configure the repositoryId/projectName|\<configuration\><br>\<repository\>dockerId/${project.name}\</repository\><br>\<tag\>${project.version}\</tag\><br>\</configuration\>|
|Step 2|In DockerforDesktop login to dockerhub|docker login<br>UserName:dockerId<br>Password:password|
|Step 3|Upload DockerImage to DockerHub |docker push dockerId/ImageName:tagName|

### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b)Fully Automatic Method to Push to DockerHub:<br>

|Steps|Usage|Command|
|-----|-----|-------|
|Step 1|Adding the DockerHub Repo details|\<servers\><br>&nbsp;&nbsp;\<server\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<id\>docker-repo.example.com\</id\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<username\>me\</username\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<password\>mypassword\</password\><br>&nbsp;&nbsp;\</server\><br>&nbsp;&nbsp;\</servers\>|
|Step 2|Add the goal|\<execution\><br>&nbsp;&nbsp;\<goals\><br>&nbsp;&nbsp;&nbsp;&nbsp;\<goal\>push\</goal\><br>\<goals\><br></execution>|