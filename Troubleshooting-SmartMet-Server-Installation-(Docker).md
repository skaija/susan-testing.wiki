Table of Contents
=================
  * [Table of Contents](#table-of-contents)
  * [Querydata engine does not work](#querydata-engine-does-not-work)
  * [Customizing proxy settings](#customizing-proxy-settings)
  * [TimeSeries plugin does not work](#timeseries-plugin-does-not-work)

# Querydata engine does not work

When trying to test the container, the query below does not return anything and gives no error message either:
```
http://hostname:8080/admin?what=qengine
```
Note: Replace hostname with your host machine name, by localhost or by host-ip. This depends on where you have the container you are using.

1. Review file querydata.conf
```
$ less querydata.conf
```
You will see something like this:
```
verbose = true;

# Note: order is significant
producers =
[
        "hirlam_europe_surface"
#        "hirlam-knmi_europe_surface",
#       "icon_world_surface",
#       "icon_world_pressure",
#       "gfs_world_surface",
#       "gfs_world_pressure",
#       "gem_world_surface",
#       "gem_world_pressure",
#       "gensavg_world_surface",
#       "gensctrl_world_surface",
#       "hbm-fmi"
];

// types: grid, points
// leveltypes: surface, pressure, model

hirlam_europe_surface:
{
        alias                   = "hirlam";
        directory               = "/smartmet/data/hirlam/eurooppa/pinta/querydata";
        pattern                 = ".*_hirlam_eurooppa_pinta\.sqd$";
        forecast                = true;
        type                    = "grid";
        leveltype               = "surface";
        refresh_interval_secs   = 60;
        number_to_keep          = 4;
        multifile               = true;
};

hirlam_europe_pressure:
{
        alias                   = "hirlam_pressure";
        directory               = "/smartmet/data/hirlam/pressure";
        pattern                 = ".*_hirlam_europe_pressure\.sqd$";
        forecast                = true;
        type                    = "grid";
        leveltype               = "pressure";
        refresh_interval_secs   = 60;
        number_to_keep          = 2;
};

hirlam-knmi_europe_surface:
{
        alias                   = "hirlam-knmi";
        directory               = "/smartmet/data/hirlam-knmi/surface";

etc...
```

2. Go inside the container. 
```
$ docker exec -i -t contaner_id /bin/bash
```
3. Check if the directory paths of each producer in the container are the same as in the configuration file. If they are not the same modify the querydata.conf on your host machine to match the container directory structure.

4. Retest the issue

# Customizing proxy settings

1. Review steps defined at **docker docs** under "Control and configure Docker with systemd / HTTP/HTTPS proxy":

https://docs.docker.com/engine/admin/systemd/

# TimeSeries plugin does not work

When trying to test the plugin, the query returns error messages only.

1. Run for example the following request to fetch the temperature forecasted for the city of Helsinki:

```
http://hostname:8080/timeseries?format=debug&place=Helsinki&param=name,time,temperature
```

**Note:** Replace hostname with your host machine name, by localhost or by host-ip. This depends on where you have the container you are using.

It returns errors like below:

```
### **2017-Jun-14 06:21:21**

Request processing exception!

Function :virtual void SmartMet::Plugin::TimeSeries::Plugin::requestHandler(SmartMet::Spine::Reactor&, const SmartMet::Spine::HTTP::Request&, SmartMet::Spine::HTTP::Response&)
Location :timeseries/Plugin.cpp:4063
Parameters :
URI = /timeseries?format=debug¶m=name%2Ctime%2Ctemperature&place=Helsinki
Operation failed!

Function :void SmartMet::Plugin::TimeSeries::Plugin::query(const SmartMet::Plugin::TimeSeries::State&, const SmartMet::Spine::HTTP::Request&, SmartMet::Spine::HTTP::Response&)
Location :timeseries/Plugin.cpp:4009
TimeSeries plugin failed to parse query string options!

Function :SmartMet::Plugin::TimeSeries::Query::Query(const SmartMet::Plugin::TimeSeries::State&, const SmartMet::Spine::HTTP::Request&, SmartMet::Plugin::TimeSeries::Config&)
Location :timeseries/Query.cpp:285
Operation failed!

Function :SmartMet::Engine::Geonames::LocationOptions SmartMet::Engine::Geonames::Engine::parseLocations(const SmartMet::Spine::HTTP::Request&) const
Location :geonames/Engine.cpp:919
Operation failed!

Function :SmartMet::Spine::LocationPtr SmartMet::Engine::Geonames::Engine::nameSearch(const string&, const string&) const
Location :geonames/Engine.cpp:263
Operation failed!

Function :SmartMet::Spine::LocationList SmartMet::Engine::Geonames::Engine::nameSearch(const Locus::QueryOptions&, const string&) const
Location :geonames/Engine.cpp:396
Operation failed!

Function :SmartMet::Spine::LocationList SmartMet::Engine::Geonames::Engine::Impl::name_search(const Locus::QueryOptions&, const string&)
Location :geonames/Impl.cpp:2033
[Runtime error] Failed to connect to FmiNames database: could not connect to server: Connection refused Is the server running on host "localhost" (::1) and accepting TCP/IP connections on port 5432? could not connect to server: Connection refused Is the server running on host "localhost" (127.0.0.1) and accepting TCP/IP connections on port 5432?

Function :SmartMet::Spine::LocationList SmartMet::Engine::Geonames::Engine::Impl::name_search(const Locus::QueryOptions&, const string&)
Location :geonames/Impl.cpp:2033
```

2. Make sure that the FmiNames database is available in your docker installation and file geonames.conf has been configured correctly. You should have a separate docker-image fmidev/fminames-noreplicate.

3. Add the missing setups and retest the issue