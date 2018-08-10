**Bleeding-edge Testing**  

The _bleeding-edge_ development tag **edge** is the next **Docker** tag release(s).  This means that, during its lifetime, the **edge** source will undergo many modifications before it becomes useful.  

For the _very brave_, if an _edge_ tag is available, the following  instructions will download, rename and install the _edge_ version.  

Good luck.  Please remember that just because it is named **9.5.3** does **not** mean that it is no longer bleeding-**edge**. Don't expect it to work.

**ewsdocker/debian-nodejs:edge**  
<ul>

**photon-edge** is the **Docker** tag for the **GitHub** development version, and future **Docker** release tag, **9.5.3**.

    docker pull ewsdocker/debian-nodejs:edge
    docker tag ewsdocker/debian-nodejs:edge ewsdocker/debian-nodejs:9.5.3
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-nodejs-9.5.3:/root \
               --name=debian-nodejs-9.5.3 \
           ewsdocker/debian-nodejs:9.5.3 lms-setup  

optional step (clean up the **docker images**):

    docker rmi ewsdocker/debian-nodejs:edge  

To create and run the container, run **Debian-Nodejs 9.5.3** from the _Programming_ category of any desktop menu, or the following should work from the command-line:

    docker run -it \
               --rm \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/workspace-openjre-9.5.3:/workspace \
               -v ${HOME}/.config/docker/debian-nodejs-9.5.3:/root \
               --name=debian-nodejs-9.5.3 \
           ewsdocker/debian-nodejs:9.5.3 /bin/bash  

Refer to the **[Command-line Interface](https://github.com/ewsdocker/debian-nodejs/wiki/CommandLineInterface) Wiki** page for details about how to connect to this container.

</ul>  

____  

[About Node-js&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-nodejs/wiki/Nodejs)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Docker Tags](https://github.com/ewsdocker/debian-nodejs/wiki/DockerTags)  
