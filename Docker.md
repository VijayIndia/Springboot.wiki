**Introduction:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;i)The Next Level of Virtualization is Containerization where the resources are efficiently split and used. Docker is one of the Containers.<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii)Virtualization Layer is called Hypervisor<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii)Multiple Containers will share the kernel of Single Operating System.<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv)Next Level of Containerization technology is Serverless Computing Ex:AWS Lambda where we have only functions.<br>
&nbsp;&nbsp;&nbsp;&nbsp;v)Docker Architecture is Server-Client Architecture
|Server/Client|Usage|
|--------------------------|------------------------------------------------------|
|Docker Daemon(Server)|All Local Images,Containers,Interaction with DockerHub are managed by Docker Daemon|
|Docker Desktop(Client)|All requests are made to Docker Daemon| 

vi)Docker vs Virtualization<br>

|Virtualization|Docker|
|--|---|
|They have multiple OS <br>&nbsp;&nbsp;i)Host OS<br> &nbsp;&nbsp;ii)Guest OS(VM OS) |They have only 1 OS <br>&nbsp;&nbsp; i)Host OS|
|It has Hypervisor|It has Docker Engine|
 

**Need for Kubernetes:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;i)When we have more number of containers installed in our machine- we use Kubernetes or Swarm to manage those containers<br> 
&nbsp;&nbsp;&nbsp;&nbsp;ii)When we have less number of containers -we don't need those kubernetes or swarm.<br>

**Docker Image Vs Container:**<br>

|Docker Image|Docker Container|
|--|--|
|Image is a constant |An instance of Docker Image  |
|Example: OperatingSystem in CD |Example: Windows OS installed in our machine|
|'Created' is the day on which the image has been released|'Created' is the day on which the container has been instantiated in our machine|

**Commands:**<br>

|Basic Commands|Usage|
|--|--|
|docker| To list all the Docker Commands|
|docker commandName --help|if in case details about specific command is needed Ex:docker container --help|
|docker --version|Checking the Version of Docker|
|docker version|Detailed Version of Docker|
|docker info|Installation details of docker|
|docker events|To display all the internal actions happening in Docker Engine |
|docker system df|To display the resources count of Images, Containers, Caches -Both Total and Active which are managed by Daemon|

|Image Commands|Usage|
|-------------|------|
|docker search [imagename]|To Search for Images in DockerHub|
|docker pull [imagename]|To Pull Images from DockerHub|
|docker tag imageName:oldVersion imageName:tagName|To rename the Docker Image tag from latest to meaningful version <br>Ex: docker tag alpine:latest alpine:3.10|
|docker build -t ImageName:tagName .|i)To Create an Image from Docker File<br>ii)Don't forget the **"."** at the end|
|docker images or docker image ls|To View the list of Docker Images |
|docker image history [imagename]|To View the Steps involved in creating the Docker Images|
|docker image inspect [imagename]|To View the detailed info of Docker Image,Containers associated with that image and a lot|
|docker rmi [image_name1] [image_name2]<br> or<br> docker image remove [imageid]|Deleting Docker Image|
|docker rmi $(docker images -q)|To delete all the Docker Image|
|docker rmi $(docker images -q) -- force|To force delete all the Docker Image|

|Container Commands|Usage|
|-------|------|
|docker ps -a or docker container ls -a |To View All Containers|
|docker ps or docker container ls |To list all running containers|
|docker inspect containerId|To View the detailed info of a particular container<br> **Ex:** docker container inspect 6478|
|docker cp LocalMachine/fileName containerId:/folder|i)To copy the file from Local Machine Folder to docker Folder<br>**Ex:** docker cp target/hello.jar containerId:/tmp|
|docker commit containerId ImageName:tagName|Creating a Image from the existing Container<br>**Ex:** docker commit 2b870 first:1.0 |
|docker commit --change=CMD '["","",""]' containerId ImageName:tagName|Creating a Image with Startup Command to run from the existing Container<br>**Ex:** docker commit --change='CMD ["java","-jar","/tmp/helloWorld.jar"]' 2b870 image1:1.0 |
|docker run or docker container run|To create an instance of that image|
|docker run -name [containerName_optional] [imageName] [commands_to_run_optional]|Creating an Container from image and run the commands specified |
|docker run -it [imageName] [commands_to_run]|Creating an Interactive Shell to run the commands while container is running|
|docker run -p HostPort:ContainerPort ImageName|Mapping the ContainerPort to our localhost(System) port<br>**Ex:** docker run -p 6001:5000 in28Min/todo:1.0.0.RELEASE|
|docker run -d [imageName]|i)To run the container instance in background in detached mode<br>ii)Even if you press ctrl+c container instance will not stop<br> **Ex:** docker run -d in28Min/todo:1.0.0.RELEASE|
|docker run --restart=always [imageName]|i)To configure that container should turn on whenever Docker is restarted<br>ii)Its especially used for Database Containers as DB should be always available<br>**Ex:** docker run --restart=always mysql:8.0.19-1debian10<br>iii)By default restart=no<br>|
|docker run -m xxxm --cpu-quote yyyy |i)To Set the Maximum Memory Usage **-m** Ex: -m 512m <br> ii)To Set the maximum CPU Usage **--cpu-quote** Ex:--cpu-quote 5000<br>**Ex:** docker run -m 512m --cpu-quote 5000<br>iii)Maximum CPU Quote is 100,000|
|docker exec containerId command|i)To Execute certain commands to container<br>**Ex:** docker exec 2b8 ls /tmp<br>ii)Its mandatory to start Container by **docker run -it containerId**<br>|
|docker pause [containerid]|i)To Suspend the Container<br> **Ex:** docker pause 38155|
|docker unpause [containerId]|i)To resume the Container<br> **Ex:** docker unpause 38155|
|docker stop [containerId]|i)To stop a Particular container<br>ii)Internally it sends 'SIGTERM' signal to stop the container slowly<br> **Ex:** docker stop 38155 |
|docker kill [containerId]|i)To stop a Particular container forcefully<br> ii)Internally it sends 'SIGKILL' signal to stop the container fastly<br> **Ex:** docker kill 38155|
|docker container prune|To Delete all the Stopped containers|
|docker logs [containerId]|To view the logs of that container<br> **Ex:** docker logs cf1ae2d6cc94 |
|docker logs -f [containerId]|To view the tail logs of that container<br> **Ex:** docker logs -f cf1ae2d6cc94 |
|docker top [containerId]|To See all the process which are running inside a container<br>**Ex:** docker top cf1ae2d6cc94|
|docker stats|To display the Memory and CPU used by Container|

**Steps to Build an image from our jar(jar+Libraries):(Manually)**<br>
|Steps|Usage|Command|
|-----|------|-------|
|Step1|Build the Jar file using Maven Command|mvn clean package|
|Step2|Setup the prerequisite for running the Jar Ex: openjdk:8-jdk-alpine|docker run -dit openjdk:8-jdk-alpine<br>i)'openjdk:8-jdk-alpine' contains basic essentials to run jar |
|Step3|Copy the Jar file from machine into Jdk image|docker cp target/hello.jar containerId:/tmp|
|Step3.1|Store the Container containing our jar & jdk as an Image with startup command|docker commit ExecutableCommand containerId ImageName:tagName<br>**Ex:** docker commit --change='CMD ["java","-jar","/tmp/hello-world-rest-api.jar"]' 2b870af7fa4c firstimage:1.0  |
|Step4|Run the Jar|docker run -p 8123:8080 firstimage:1.0 |


**Steps to Build an image from our Fat jar(jar+Libraries):(through Dockerfile)**<br>
|Steps|Usage|Command|
|-----|-----|-------|
|Step1|Create a DockerFile without any Extension||
|Step2|BaseImage is specified|FROM openjdk:8-jdk-alpine|
|Step2.1|Exposing the Container Port to 8080.This is the port number used within Docker.|EXPOSE 8080|
|Step3|Adding our jar/war to BaseImage with a customizedname|ADD target/hello-world-rest-api.jar renamed-hello-world-rest-api.jar |
|Step4|Adding the Executable command to run our jar and save the DockerFile|ENTRYPOINT ["sh","-c","java -jar renamed-hello-world-rest-api.jar"]|
|Step5|Run the following command in terminal|docker build -t ImageName:tagName . <br>**Ex:** docker build -t firstImage:1.0 .|

i)As we know that Docker Caches Building Mechanism 
ii)We update our Code often ,whereas as we don't update Libraries often
iii)Also Library jars are heavy in size  
iii)so we are splitting Libraries and Jar into separate entities.
 
**Steps to Build an image from our Class files(Not Jar) and Libraries Seperately:(through Dockerfile)**<br> 
|Steps|Usage|Command|
|-----|-----|-------|
|Step1|Create a DockerFile without any Extension||
|Step2|BaseImage is specified|FROM openjdk:8-jdk-alpine|
|Step2.1|Exposing the Container Port to 8080.This is the port number used within Docker.|EXPOSE 8080|
|Step3|Adding our Libraries to BaseImage |COPY target/dependency/BOOT-INF/lib /app/lib |
|Step3|Adding our META-INF to BaseImage  |COPY target/dependency/META-INF /app/META-INF |
|Step3|Adding our Classes to BaseImage |COPY target/dependency/BOOT-INF/classes /app    |
|Step4|Adding the Executable command to Add Libraries in classpath and provide MainClass file Name and run our Project and save the DockerFile|ENTRYPOINT [<br>"java",<br>"-cp","app:app/lib/*",//Setting ClassPath for Libraries<br> "com.in28minutes.rest.webservices.restfulwebservices.RestfulWebServicesApplication"<br>]|
|Step5|Run the following command in terminal|docker build -t ImageName:tagName . <br>**Ex:** docker build -t firstImage:1.0 .|
|Step 5.1|i)This is an Additional Step to optimize the query<br>ii)We can declare some Variables and use those variables inside the Docker file |ARG DEPENDENCY=target/dependency //Declaring Dependency Variable<br>COPY ${DEPENDENCY}/BOOT-INF/lib /app/lib //Using that Dependency Variable |
