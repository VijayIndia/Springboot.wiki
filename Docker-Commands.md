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

**Commands used in Docker file:**
|Command|Usage|Example|
|------|---------|-----|
|FROM|JDK is only needed to run the jar|FROM openjdk:8-jdk-alpine|
|FROM|Tomcat like WebServer is used to run the war|FROM tomcat:8.0.51-jre8-alpine|
|ADD |i)It can copy files,directories from source to dest <br>ii)It can also download files or unzip from source to dest |Ex:ADD *.jar app.jar<br>**Ex:** ADD http://www.downloadjar.com/abc.jar def.jar|
|COPY|i)It can also copy files,directories from source to dest<br>ii)It doesn't support any other operations<br>iii)Its the recommended command compared to ADD|**Ex:** COPY *.war destination.war<br>|
|CMD|i)At runtime we can overide the CMD commands<br>ii)Now instead of running catalina.sh command it runs ping www.google.com| **Ex:** CMD ["catalina.sh","run"]<br>&nbsp;&nbsp;&nbsp;&nbsp;docker run abc.war ping www.google.com<br>|
|ENTRYPOINT|i)We can't override anything at runtime,<br>ii)if needed then we needed to give --entrypoint<br>iii)Its the recommended command compared to CMD| **Ex:** ENTRYPOINT ["sh","-c","java -jar /app.jar"]<br>docker run in28min/hello-world:1.0.0-SNAPSHOT|


