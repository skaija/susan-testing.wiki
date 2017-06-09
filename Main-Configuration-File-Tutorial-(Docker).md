# Tutorial

This tutorial explains how to configure the main configuration file "smartmet.conf" of the SmartMet Server when using Docker.

## Prereqs

Docker software has been installed on some Linux server where you have access to already and the smartmerserver docker container is up and running.

### File smartmet.conf

The purpose of the main configuration file "smartmet.conf " is to define which plugins and engines are to be loaded when the server starts. It also defines the names and paths of the configuration files these plugins and engines are using. If you followed the “SmartMet Server Tutorial (Docker)” you have your configuration folders and files in the host machine at:

 /$HOME/dcoker-smartmetserver/smartmetconf

But inside Docker they show up under /etc/smartmet.

1.	Check what engines and plugins you have: 
```
$ less smartmet.conf
```
2.	Find attribute engines. List of engines included will look something like this:

```
engines:
{
        sputnik:
        {
                configfile      = "/etc/smartmet/engines/sputnik.conf";
        };
        contour:
        {
                configfile      = "/etc/smartmet/engines/contour.conf";
        };
        geonames:
        {
                disabled        = false;
                configfile      = "/etc/smartmet/engines/geonames.conf";
        };
        gis:
        {
                disabled        = false;
                configfile      = "/etc/smartmet/engines/gis.conf";
        };
        querydata:
        {
                configfile      = "/etc/smartmet/engines/querydata.conf";
        };
};
```
3.	Find attribute plugins. List of plugins included will look something like this:

```
plugins:
{
        admin:
        {
                configfile      = "/etc/smartmet/plugins/admin.conf";
        };
        download:
        {
                configfile      = "/etc/smartmet/plugins/download.conf";
        };
        timeseries:
        {
                configfile      = "/etc/smartmet/plugins/timeseries.conf";
        };
        wms:
        {
                configfile      = "/etc/smartmet/plugins/wms.conf";
        };
};
```

4. Use Nano or some other editor to enable/disable or add/remove engines and plugins if needed.

Plugin and engine specific configuration tutorials can be found under the Plugin/Engine wiki page in question.