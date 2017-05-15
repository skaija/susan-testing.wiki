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


4. Verify the fmidev/smartmetserver image is there by command: **docker images**


![](https://github.com/skaija/susan-testing/blob/master/Docker%20images.PNG)


5. Start the SmartMet server locally by running the **docker run** command. The command first creates a writeable container layer (smartmetserver) over the specified image (fmidev/smartmetserver), and then starts it using the specified command. Using the command below also makes the container to run in background (-d), gets it restarted always regardless of the exit status, uses folder $HOME/data:/smartmet/data and binds port 80 of the container to port 8080 on the host machine.

**docker run -d --restart=always --name smartmetserver -v $HOME/data:/smartmet/data \ -p 8080:80 fmidev/smartmetserver**

_I'm wondering if this command needs to be modified? Should we use fmidev/smartmetserver or meteofi/smartmetserver? Is the command explanation correct?_