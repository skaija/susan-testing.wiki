# Tutorial

This tutorial explains how to get a Docker version of the SmartMet Server and how to configure it.

## Prereqs

Docker software has been installed already.

## Getting Docker version of the SmartMet Server

1. Go to the place where public Docker contents are: https://hub.docker.com/
2. Search for Smartmet and you will get a page like below:


![](https://github.com/skaija/susan-testing/blob/master/Smartmet%20public.PNG)


3. Get the image by using command: **docker pull fmidev/smartmetserver**


![](https://github.com/skaija/susan-testing/blob/master/Docker%20pull.PNG)


4. Verify the smartmetserver image is there by command: **docker images**


![](https://github.com/skaija/susan-testing/blob/master/Docker%20images.PNG)


5. Start the smartmet server locally by running the docker run command. This will create and start a container with name smartmetserver: **docker run -d --restart=always --name smartmetserver -v $HOME/data:/smartmet/data \ -p 8080:80 meteofi/smartmetserver**

_I'm wondering if this command needs to be modified..._