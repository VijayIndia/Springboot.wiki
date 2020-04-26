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


|Image Commands|Usage|
|-------------|------|
|docker search [imagename]|To Search for Images in DockerHub|
|docker pull [imagename]|To Pull Images from DockerHub|
|docker tag imageName:oldVersion imageName:tagName|To rename the Docker Image tag from latest to meaningful version <br>Ex: docker tag alpine:latest alpine:3.10|
|docker images or docker image ls|To View the list of Docker Images |
|docker rmi [image_name1] [image_name2]|Deleting Docker Image|
|docker rmi $(docker images -q)|To delete all the Docker Image|
|docker rmi $(docker images -q) -- force|To force delete all the Docker Image|

|Container Commands|Usage|
|-------|------|
|docker ps -a or docker container ls -a |To View All Containers|
|docker ps or docker container ls |To list all running containers|
|docker run|To create an instance of that image|
|docker run -name [containerName_optional] [imageName] [commands_to_run_optional]|Creating an Container from image and run the commands specified |
|docker run -it [imageName] [commands_to_run]|Creating an Interactive Shell to run the commands|
|docker run -p HostPort:ContainerPort ImageName|Mapping the ContainerPort to our localhost(System) port<br>**Ex:** docker run -p 6001:5000 in28Min/todo:1.0.0.RELEASE|
|docker run -d [imageName]|i)To run the container instance in background in detached mode<br>ii)Even if you press ctrl+c container instance will not stop<br> **Ex:** docker run -d in28Min/todo:1.0.0.RELEASE|
|docker container stop containerId|To stop a Particular container<br> **Ex:** docker container stop 38155 |
|docker logs containerId|To view the logs of that container<br> **Ex:** docker logs cf1ae2d6cc94 |
|docker logs -f containerId|To view the tail logs of that container<br> **Ex:** docker logs -f cf1ae2d6cc94 |