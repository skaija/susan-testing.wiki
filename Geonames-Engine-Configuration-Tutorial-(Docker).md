# Tutorial

This tutorial explains how to configure the geonames engine of the SmartMet Server when using Docker.

## Prereqs

Docker software has been installed on some Linux server where you have access to and the smartmetserver docker container is up and running.
The geonames engine and the configuration file it uses have been defined in the main configuration file smartmet.conf already.

### File geonames.conf

The purpose of the file "geonames.conf" is to define several configuration attributes that are needed for specifying the location services. If you followed the “SmartMet Server Tutorial (Docker)” you have your configuration folders and files in the host machine at $HOME/docker-smartmetserver/smartmetconf but inside Docker they show up under /etc/smartmet. 

1. Go to the correct directory and enter command below to review the file:


```
$ less geonames.conf
```

You will see something like this:

```
# This is mostly for debugging

verbose = false;

# Fix roadstation names to be splittable into words

remove_underscores = true;

# This affects autocomplete. For example using en_US would mean
# Ä and A would be considered equivalent.

locale = "fi_FI.UTF-8";

# DEM data. If this is omitted, the dem value will always be NaN
#demdir = "/smartmet/share/gis/rasters/viewfinder";

# Do not use too high resolution data to avoid page faults
# 0 meters = allow highest possible resolution
# 50 meters disables Scandinavian 30 m data.
# 100 disables global 90 meter data.

maxdemresolution = 0;

# LandCover data
#landcoverdir = "/smartmet/share/gis/rasters/globcover";

# Database settings. Do NOT use the full name, use the alias only
# because different networks use different full host names but
# the same alias.

database:
{
        disable  = false;
        host     = "localhost";
        user     = "fminames_user";
        database = "fminames";
        pass     = "gamer";

        # For quick memory leak tests with valgrind:
        where:
        {
        #       geonames = "keyword='synop_fi'";
        }
etc...
```

2. Use Nano or some other editor to enable/disable configuration attributes or to change their values if needed.

## Configuration attributes

### verbose 
This is mostly used for debugging and is set to false by default.
```
verbose = false;
```

### remove_underscores
This is used to state whether the station names should be splittable into words or not.
```
remove_underscores = true;
```

### locale
This is used for defining the user's format for the specification of language and affects autocomplete too. For example using en_US would mean that Ä and A would be considered equivalent. Example of the locale for Finnish language below: 
```
locale = "fi_FI.UTF-8";
```

### demdir
This parameter is used to define demdata directory.
```
#demdir = "/smartmet/share/gis/rasters/viewfinder";
```

### maxdemresolution
This is related to DEM data. If this is omitted, the dem value will always be NaN. Do not use too high resolution data to avoid page faults.

* 0 meters allows the highest possible resolution.
* 50 meters disables Scandinavian 30 m data.
* 100 disables global 90 meter data.
```
maxdemresolution = 0;
```

### landcoverdir
This parameter is used to define landcover data directory.
```
#landcoverdir = "/smartmet/share/gis/rasters/globcover";
```

### database
This parameter is used to define database settings. **Do NOT** use the full name. Use the alias only because different networks use different full host names but the same aliases.
```
database:
{
        host     = "localhost";
        user     = "fminames_user";
        database = "fminames";
        pass     = "gamer";

        # For quick memory leak tests with valgrind:
        where:
        {
        }
}
```

### cache
This parameter is used to define the maximum cache size in bytes.
```
cache:
{
        # Cache maximum size
        max_size        = 10000000;
};
```

### priorities
This parameter is used to specify priorities of:
* populations 
* features / default_features (feature priority for a particular region or country)
* FI_features (country specific features) 
* areas within a country (priorities of areas within a country)
* countries (the country code from the [ISO 3166-1 aplha-2 codes](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) along with the priority index)
```
priorities:
{
   # Divide population to get score

   populations:
   {
      FI = 2000;        // Finland
      AX = 2000;        // Aland
      EE = 10000;       // Estonia
etc...
   };
```

```
   features:
   {
        default = "default_features";
        FI      = "FI_features";
   };
   default_features:
   {
        PPLC    = 35;    // populated place
        SKI     = 28;    // skiing place
        PPLA    = 25;
        PPLG    = 25;
        PPLA2   = 25;
        PPLA3   = 25;
        PPL     = 20;
        ADM2    = 20;    // we do not know which ones are municipalities around the world
        ADM3    = 20;
        PPLX    = 19;
        ADMD    = 14;
        ISL     = 12;
        POST    = 10;
        default = 0;
   };
```

```
   FI_features:
   {
        PPLC    = 35;    // populated place
        SKI     = 28;    // skiing place
        PPLA    = 25;
        PPLG    = 25;
        PPL     = 20;
        PPLA2   = 20;
        PPLA3   = 20;
        PPLX    = 19;
        ISL     = 12;
        POST    = 10;
        ADM1    = 0;     // Åland municipalities
        ADM2    = 0;     // Obsolete category in Finland (only Åland is ADM2)
        ADM3    = 2;     // Finland municipalities
        ADMD    = 1;
        default = 0;
   };
```

```
   areas:
   {
        Helsinki = 2;
        Espoo    = 1;
        Vantaa   = 1;
        Turku    = 1;
        Tampere  = 1;
        Oulu     = 1;
        default  = 0;
   };
```

```
   countries:
   {
        FI = 15;
        AX = 15;
        SE = 12;
        NO = 10;
        DK = 10;
        EE = 9;
        default = 0;
   };

};
```


