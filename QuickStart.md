### Quick Start

The information on this page has been tailored to get the **ewsdocker/debian-nodejs** container built as simply as possible.  

____  
#### Downloading ewsdocker/debian-nodejs (optional)

<ul>  

Although downloading the **ewsdocker/debian-nodejs** docker _image_ to the local docker _host_ is not required (it will be loaded automatically on the first run), it can be useful to pre-load the docker _image_ so there is no waiting when the need for the docker _container_ arises.  

    docker pull ewsdocker/debian-nodejs

will download the **latest** version to the docker _host_.  The following command

    docker pull ewsdocker/debian-nodejs:0.0.1  

will download the **0.0.1** version of the docker _image_, and the command  
  
      docker pull ewsdocker/debian-nodejs:edge  
  
will download the **edge** version to the docker _host_.  

</ul>  

____  
#### Displaying the container _version_ information.  
<ul>  

The following command 

    docker run --rm ewsdocker/nodejs lms-version  

will display the image build information.  The output should look something like:

    docker run --rm ewsdocker/debian-nodejs lms-version  
    2018-05-02 01:31:50,841 CRIT Set uid to user 0  
    
    Debian v. 9.4  
    ewsdocker/debian-base:3.0.5 (debian-9.4), 2018-04-28 @ 20:30:22  
    ewsdocker/debian-nodejs:0.0.2 (node.js v. 9.x), 2018-05-01 @ 22:21:08  
    
    Shut down  

</ul>  
____  

[Home&nbsp;&nbsp;<==&nbsp;&nbsp;BACK](https://github.com/ewsdocker/debian-nodejs/wiki)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[NEXT&nbsp;&nbsp;==>  Command-line Interface](https://github.com/ewsdocker/debian-nodejs/wiki/CommandLineInterface)  
