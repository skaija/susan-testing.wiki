# Tutorial

This tutorial explains how to get Docker version of the SmartMet Server.

## Prereqs

Docker software has been installed on some Linux server already.

## Getting Docker version of the SmartMet Server

1. Go to the place where public Docker contents are: https://hub.docker.com/
2. Search for Smartmet and you will get a page like below:


![](https://github.com/skaija/susan-testing/blob/master/Smartmet%20public.PNG)


3. You can get the image of fmidev/smartmetserver by using command: **docker pull fmidev/smartmetserver**


![](https://github.com/skaija/susan-testing/blob/master/Docker%20pull.PNG)


4. Verify the fmidev/smartmetserver image is there by command: **docker images**


![](https://github.com/skaija/susan-testing/blob/master/Docker%20images.PNG)


5. Start the SmartMet server locally by running the **docker run** command. The command first creates a writeable container layer (smartmetserver) over the specified image (fmidev/smartmetserver), and then starts it using the specified command. Using the **docker run** command below does the following:

* makes the container to run in the background (-d)
* gets it restarted always regardless of the exit status
* uses folder /smartmet/data:/smartmet/data for data
* uses folder $HOME/docker-smartmetserver/smartmetconf:/etc/smartmet for configuration files if they are located on your host machine
* binds port 80 of the container to port 8080 on the host machine.

**docker run -d --restart=always --name smartmetserver -v /smartmet/data:/smartmet/data -v $HOME/docker-smartmetserver/smartmetconf:/etc/smartmet -p 8080:80 fmidev/smartmetserver**