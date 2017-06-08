# Tutorial

This tutorial explains how to get Docker version of the SmartMet Server.

## Prereqs

Docker software has been installed on some Linux server where you have access to already.

## Getting Docker version of the SmartMet Server

1. Go to the place where public Docker contents are: https://hub.docker.com/ to verify what is available
2. Search for Smartmet and you will get a page like below. Select fmidev/smartmetserver.


![](https://github.com/skaija/susan-testing/blob/master/Smartmet%20public.PNG)

Plugin and engine specific configuration tutorials can be found under the Plugin wiki page in question.


3. There are two ways to create the docker image

a. You can build a fresh image by using **docker build** command. The command below will create a fresh image from a dockerfile that is located on your local filesystem.
```
$ docker build --no-cache -t fmidev/smartmetserver .
```
b. Or you can get the existing image of fmidev/smartmetserver by using command: 
```
$ docker pull fmidev/smartmetserver
```

![](https://github.com/skaija/susan-testing/blob/master/Docker%20pull.PNG)

4. Verify the fmidev/smartmetserver image is there by command **docker images**
```
$ docker images
```
![](https://github.com/skaija/susan-testing/blob/master/Docker%20images.PNG)

5. Get configuration files to your host machine before you create the container. This is useful in case you will need to remove the container and recreate it with new parameters for some reason later (existing container cannot be changed). That way you will not loose the configuration done already even if the container is removed.
```
$ git clone https://github.com/fmidev/docker-smartmetserver.git
```
6. Start the SmartMet server locally by running the **docker run** command. Command below will do the following:

* Creates a writeable container layer (smartmetserver) over the specified image (fmidev/smartmetserver)
* Starts the smartmetserver container
* Makes the container to run in the background (-d)
* Gets it restarted always regardless of the exit status
* Uses folder /smartmet/data inside the container for data
* Uses folder $HOME/docker-smartmetserver/smartmetconf:/etc/smartmet for configuration files
(files were retrieved in step 5 already)
* Binds port 80 of the container to port 8080 on the host machine.
```
$ docker run -d --restart=always --name smartmetserver -v /smartmet/data:/smartmet/data -v $HOME/docker-smartmetserver/smartmetconf:/etc/smartmet -p 8080:80 fmidev/smartmetserver
```
7. Test your container in browser with example below that should return some Broadcast Cluster Information:

http://hostname:8080/admin?what=clusterinfo

Note! replace hostname with your host machine name, by localhost or by host-ip. This depends on where you have the container you are using.

**Additional steps:**

a. You can get data from external sources using the script you can find from:

https://github.com/fmidev/opendata-resources/tree/master/examples/fmiopendata-client/python

b. Change data to querydata using the instructions you can find from:

https://github.com/fmidev/smartmet-qdtools/wiki/gribtoqd

This is needed when data is imported from external sources to SmartMet-system.

**Configuration**

Review **Main Configuration File Tutorial (Docker)** for configuring the main configuration file smartmet.conf.
Plugin and engine specific configuration tutorials can be found under the Plugin wiki page in question.
