## Quick Start

The information on this page has been tailored to get the **ewsdocker/debian-nodejs** container built as simply as possible.  

____  
### Downloading ewsdocker/debian-nodejs (optional)
Although downloading the **ewsdocer/debian-nodejs** docker _image_ to the local docker _host_ is not required (it will be loaded automatically on the first run), it can be useful to pre-load the docker _image_ so there is no waiting when the need for the docker _container_ arises.  

    docker pull ewsdocker/debian-nodejs

will download the **latest** version to the docker _host_.  The following command

    docker pull ewsdocker/debian-nodejs:0.0.1  

will download the **0.0.1** version of the docker _image_, and the command  
  
      docker pull ewsdocker/debian-nodejs:edge  
  
will download the **edge** version to the docker _host_.  

____  
### Installing the _Run_ script
The following command will install the **debian-nodejs.run** script into the designated **/userbin** folder on the docker host:

    docker run --rm \
               --mount type=bind,source=${HOME}/bin,target=/userbin ewsdocker/debian-nodejs \
               --mount type=bind,source=${HOME}/.config/docker/eclipse/php,target=/root \
           /usr/local/bin/setup  


After the above command completes, the **run** script will be found in the user's **~/bin** directory. And, beginning with _version 1.1.3_, the Eclipse icon, **icon.xpm**, will be placed in the _${HOME}/.config/docker/eclipse/php_ folder on the docker _host_. 
____  
#### debian-nodejs.run  

Assuming that the following volume definition 

    --mount type=bind,source=${HOME}/bin,target=/userbin  

as shown in the example above, the debian-nodejs.run script can be started with  

    ~/bin/debian-eclips-php.run

The script is a sample and should be modified for personal use.  Refer to the discussion below.

    docker run -e DISPLAY=unix${DISPLAY} \
               --mount type=bind,source=/tmp/.X11-unix,target=/tmp/.X11-unix \
               --mount type=bind,source=${HOME}/.Xauthority,target=${HOME}/.Xauthority \
               --mount type=bind,source=/etc/localtime,target=/etc/localtime,readonly \
               --mount type=bind,source=${HOME}/.config/docker/eclipse/php,target=/root \
               --mount type=bind,source=/media/dev-2018/git/ewsdocker,target=/project \
               --mount type=bind,source=/media/dev-2018,target=/source \
               --mount type=bind,source=/media/dev-2018/workspace,target=/workspace \
               --name=debian-nodejs \
           ewsdocker/debian-nodejs:latest  

____  
#### Mapping docker host resources to the docker container
The following is a list of exposed volumes and the intended use:
____  

<table>
  <tr>
    <td><b>/workspace</b></td>
    <td>
      Maps the <b>/workspace</b> directory on the docker <i>container</i> to the <b>workspace</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>--mount type=bind,source=${HOME}/workspace,target=/workspace</b>
      <br><br>
      will map the <b>/workspace</b> directory on the docker <i>container> to the user's <b>~/workspace</b> directory on the docker <i>host</i>.
    </td>
  </tr>
</table>  

____  

<table>
  <tr>
    <td ><b>/userbin</b></td>
    <td>
      Maps the <b>/userbin</b> directory on the docker <i>container</i> to the <b>bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>--mount type=bind,source=${HOME}/bin,target=/userbin</b>
      <br><br>
      will map the <b>/userbin</b> directory on the docker <i>container> to the user's <b>~/bin</b> directory on the docker <i>host</i>.
    </td>
  </tr>
</table>  

____  

<table>
  <tr>
    <td ><b>/library</b></td>
    <td>
      A user-defined directory that maps the <b>/library</b> directory on the docker <i>container</i> to a directory on the docker <i>host<i>.
      <br>
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>--mount type=bind,source=/usr/local/share/library,target=/library</b>
      <br><br>
      will map the <b>/library</b> directory on the docker <i>container</i> to the <b>/usr/local/share/library</b> directory on the docker <i>host</i>.
    </td>
  </tr>
</table>  

____  

<table>
  <tr>
    <td ><b>/source</b></td>
    <td>
      A user-defined directory that maps the <b>/source</b> directory on the docker <i>container</i> to a directory on the docker <i>host</i>.<br>
    </td>
  </tr>
  <tr>
    <td colspan=2>
      For example,
      <br><br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>--mount type=bind,source=/media/dev-2018/ewsdocker,target=/source</b>
      <br><br>
      will map the <b>/source</b> dirctory on the docker <i>container</i> to the <b>/media/dev-2018/ewsdocker</b> directory on the docker <i>host</i>.
    </td>
  </tr>
</table>  

____  
### Persistence
In order to persist the Eclipse application state, a location on the docker _host_ must be provided to store the necessary information.  This can be accomplished with the following volume option in the run command:

    --mount type=bind,source=${HOME}/.config/eclipse,target=/root  

Since the information is stored in the docker _container_ **/root** directory, this statement maps the user's **~/.config/eclipse** docker _host_ directory to the **/root** directory in the docker _container_.  
____  
### Timestamps
It is important to keep the time and date on docker _host_ files that have been created and/or modified by the docker _containter_ synchronized with the docker _host_'s settings. This can be accomplished as follows:

    --mount type=bind,source=/etc/localtime,target=/etc/localtime,readonly  

____  
### About the X11 Server / GUI Stack
The **ewsdocker/debian-nodejs** image is built on the [EarthWalkSoftware/debian-base-gui](https://github.com/EarthWalkSoftware/debian-base-gui/wiki) docker image, which provides the **X11-Server** stack and several **GUI** system elements.  The **X11-Server** stack is configured in the _docker run_ command as follows:

    docker run -e DISPLAY=unix${DISPLAY} \
               --mount type=bind,source=/tmp/.X11-unix,target=/tmp/.X11-unix \
               --mount type=bind,source=${HOME}/.Xauthority,target=${HOME}/.Xauthority \

Since these options are _the same for all gui containers_, they should probably be the first options in the docker run command.
____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-nodejs/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Node.js](https://github.com/ewsdocker/debian-nodejs/wiki/Nodejs)  
