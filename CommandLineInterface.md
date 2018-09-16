**Command Line Interface**  
____  

**Connecting to the ewsdocker/debian-nodejs container**  

Once the container has been installed (only needs to be done one time for each release of the container), the following **docker** command will run the container and start the **bash** command shell:

    docker run -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}:/user \
               -it \
               --rm \
               -v ${HOME}/.config/docker/debian-nodejs-9.5.4:/root \
               --name=debian-nodejs-9.5.4 \
           ewsdocker/debian-nodejs:9.5.4 /bin/bash  

**Note:** This is the same **Docker** _run_ command that would be executed using the application desktop, in the previous section.  

____  

**Persisting Container Modifications**  

The changes made to a running container are volatile, to say the least.  They will disappear the next time a **docker rm** is performed on the container, or if the container was created (_docker run_) with the **--rm** option, and it is exited.  

Performing a **docker commit** command on the running container will save the container configuration in a new docker image.  Refer to the [Docker Commit - Commit a container](https://docs.docker.com/engine/reference/commandline/commit/#commit-a-container) example at [Docker Docs](https://docs.docker.com/).

____  
[QuickStart&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-nodejs/wiki/QuickStart)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  About Node-js](https://github.com/ewsdocker/debian-nodejs/wiki/Nodejs)  
