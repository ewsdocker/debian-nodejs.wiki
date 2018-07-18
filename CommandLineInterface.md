## Command Line Interface


If <b>ewsdocker/debian-nodejs</b> is going to be a member of a <b>Java</b> stack, and not be accessed directly from the command-line, the container does not need to be installed, as long as the <b>Java</b> stack application follows the <b>ewsdocker/debain</b> setup rules.

#### Installing ewsdocker/debian-nodejs  

<ul>  

The following <b>Docker</b> command will install <b>ewsdocker/debain-nodejs</b> and make it ready to be executed from the console command-line.  This procedure needs to be performed <i>once</i> for each release of <b>ewsdocker/debian-nodejs</b>.

    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-nodejs:/root \
               --name=setup-nodejs-0.0.3 \
           ewsdocker/debian-nodejs-0.0.3 lms-setup  

Following the installation, an application desktop file will be installed, and a link to execute the <b>Docker</b> run statement shown in the next section under either the <i>Other</i> or <i>Programming</i> desktop menu catagories.  

</ul>  

____  

#### Testing the ewsdocker/debian-nodejs container  

<ul>  

Once the container has been installed (only needs to be done one time for each release of the container), the following <b>docker</b> command will run the container and start the <b>bash</b> command shell:

    docker run -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/.config/docker/debian-nodejs:/root \
               -v ${HOME}:/user \
               -it \
               --rm \
               --name=debian-nodejs-0.0.3 \
           ewsdocker/debian-nodejs:0.0.3  

<b>Note:</b> This is the same <b>Docker</b> <i>run</i> command that would be executed using the application desktop, in the previous section.  

</ul>  

____  

### Persisting Container Modifications
The changes made to a running container are volatile, to say the least.  They will disappear the next time a **docker rm** is performed on the container, or if the container was created (_docker run_) with the **--rm** option, and it is exited.  

Performing a **docker commit** command on the running container will save the container configuration in a new docker image.  Refer to the [Docker Commit - Commit a container](https://docs.docker.com/engine/reference/commandline/commit/#commit-a-container) example at [Docker Docs](https://docs.docker.com/).

____  
[QuickStart&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-nodejs/wiki/QuickStart)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Node-js](https://github.com/ewsdocker/debian-nodejs/wiki/Nodejs)  
