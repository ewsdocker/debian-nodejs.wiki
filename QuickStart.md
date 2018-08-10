**Quick Start**

The information on this page has been tailored to get the **ewsdocker/debian-nodejs** container built as simply as possible.  

____  

**Installing ewsdocker/debian-nodejs**  

The following scripts will download the selected **ewsdocker/debian-nodejs** image, create a container, setup and populate the directory structures, create the run-time scripts, and install the application's desktop file(s).  

The <i>default</i> values will install all directories and contents in the <b>docker host</b> user's home directory (refer to <a href="#mapping">Mapping docker host resources to the docker container</a>, below).  

**ewsdocker/debian-nodejs:9.5.3**
  
    docker run --rm \
               -v ${HOME}/bin:/userbin \
               -v ${HOME}/.local:/usrlocal \
               -e LMS_BASE="${HOME}/.local" \
               -v ${HOME}/.config/docker:/conf \
               -v ${HOME}/.config/docker/debian-nodejs-9.5.3:/root \
               --name=debian-nodejs-9.5.3 \
           ewsdocker/debian-nodejs:9.5.3 lms-setup  

____  

**Running the installed scripts**

After running the above command script, and using the settings indicated, the docker host directories, mapped as shown in the above tables, will be configured as follows:

 - the executable scripts have been copied to **~/bin**;  
 - the application desktop file(s) have been copied to **~/.local/share/applications**, and are availablie in any _task bar_ menu;  
 - the associated **debian-nodejs-"version"** executable script (shown below) will be found in **~/.local/bin**, and _should_ be customized with proper local volume names;  

____  

**Executable scripts**  

**ewsdocker/debian-nodejs:9.5.3**  
  
    docker run -it \
               --rm \
               -v /etc/localtime:/etc/localtime:ro \
               -v ${HOME}/.config/docker/debian-nodejs-9.5.3:/root \
               -v ${HOME}/workspace-openjre-9.5.3:/workspace \
               --name=debian-nodejs-9.5.3 \
           ewsdocker/debian-nodejs:9.5.3

Refer to the **[Command-line Interface](https://github.com/ewsdocker/debian-nodejs/wiki/CommandLineInterface) Wiki** page for details about how to connect to this container.

____  
[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-nodejs/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Command-line Interface](https://github.com/ewsdocker/debian-nodejs/wiki/CommandLineInterface)  
