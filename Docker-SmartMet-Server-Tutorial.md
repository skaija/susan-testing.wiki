# Tutorial

This tutorial explains how to get SmartMet Server from Docker and how to configure it.

## Getting the Docker version of the SmartMet Server

1. Go to: https://hub.docker.com/
2. Search for Smartmet and you will get a page like below:

![](https://github.com/skaija/susan-testing/blob/master/Smartmet%20public.PNG)

3. Get the image by pulling the fmidev/smartmetserver: **docker pull fmidev/smartmetserver**

![](https://github.com/skaija/susan-testing/blob/master/Docker%20pull.PNG)

4. Verify the image is there: **docker images**

![](https://github.com/skaija/susan-testing/blob/master/Docker%20images.PNG)

5. Start the smartmet server locally by the docker run command: **docker run -d --restart=always --name smartmetserver -v $HOME/data:/smartmet/data \ -p 8080:80 meteofi/smartmetserver**


