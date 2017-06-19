# Tutorial

This tutorial explains how to configure the TimeSeries plugin when using Docker.

## Prereqs

Docker software has been installed on some Linux server where you have access to and the smartmetserver docker container is up and running. The TimeSeries plugin and the configuration file it uses have been defined in the main configuration file smartmet.conf already.

### File timeseries.conf

The purpose of the file "timeseries.conf" is to define configuration attributes so that the TimeSeries plugin can fetch the meteorological time series information over the Web using the HTTP protocol for a specific time or time interval chosen by the user. HTTP request contains the parameters needed to obtain the information in response to a query. It contains also the parameters needed for processing the results and formatting the output.

If you followed the “SmartMet Server Tutorial (Docker)” you have your configuration folders and files in the host machine at $HOME/docker-smartmetserver/smartmetconf but inside Docker they show up under /etc/smartmet. 

1. Go to the correct directory and enter command below to review the file:
```
$ less timeseries.conf 
```
You will see something like this:

![](https://github.com/skaija/susan-testing/blob/master/TimeSeriesConf.PNG)

2. Use Nano or some other editor to enable/disable configuration attributes or to change their values if needed.

## Configuration attributes

### language 
This attribute is used to define the default language used in the response (e.g. "fi", "sv", "en").
```
language             = "en";
```

### locale
This attribute is used to define the default locale value (e.g. "fi_FI", "en_US.utf8"). 
```
locale               = "en_US.utf8";
```

### observation_disabled
This attribute can be used to enable/disable the usage of the Observation-engine. It can have values "true" or "false". 
```
observation_disabled = true;
```

### precision
This attribute is used to define a list of precision names that can be used with the "precision" parameter when requesting the data. Review the Attributes table below for more details.
```
precision:
{
        // default is the first one listed

        enabled = ["normal","double","full"];

        // normal output mode for meteograms & tables
        normal:
        {
                default                 = 0;
                Precipitation1h        = 1;
        SigWaveHeight        = 1;
        CorrectedReflectivity    = 1;
        TotalPrecipitationF0    = 1;
etc...
```
## Attributes table

The table below describes the configuration attributes that can be defined in the Plugin configuration file.

<table>
<tr>
<th colspan="2"> Attribute </th> 
<th> Description </th>
</tr>
<tr><td colspan="2"> url </td> <td>The URL (or actually the URL path) of the plugin (e.g. "/timeseries") </td> </tr>
<tr><td colspan="2">timeformat </td> <td>The default time format used in the response. It can have the following values: "iso" (YYYYMMDDTHHMISS), "timestamp" (YYYYMMDDHHMI), "sql" (YYYY-MM-DD HH:MI:SS), "xml" (YYYY-MM-DDTHH:MI:SS) </td></tr>
<tr><td colspan="2"> language </td> <td>The default language used in the response (e.g. "fi", "sv", "en") </td></tr>
<tr><td colspan="2"> locale </td> <td> The default locale value (e.g. "fi_FI") </td></tr>
<tr><td colspan="2"> observation_disabled </td> <td> This attribute can be used to enable/disable the usage of the Observation-engine. It can have the values "true" or "false" </td></tr>
<tr><td colspan="2"> maxdistance</td> <td> The default maximum distance value for point forecasts </td></tr>
<tr><td rowspan="3">cache </td> <td>  memory_bytes </td> <td> The maximum size of the memory cache (in bytes)</td></tr>
<tr><td> filesystem_bytes </td><td>The maximum size of the file cache (in bytes)</td></tr>
<tr><td> timeseries_size </td><td>The number of timeseries requests that are cached internally</td></tr>
<tr><td rowspan="3">wxml </td> <td>  timestring</td> <td> The default time format used with the WXMLformat (e.g. "%Y-%b-%dT%H:%M:%S")</td></tr>
<tr><td> version</td><td>The default WXML version (e.g. "2.00")</td></tr>
<tr><td> schema</td><td>The default XSD-schema used with the WXML response </td></tr>
<tr><td> xml </td> <td> tag </td> <td>The default tag name used in the XML response</td></tr>
<tr><td> precision </td> <td> enabled </td> <td>A list of precision names that can be used with the "precision" parameter when requesting the data. Typically the following precision names are defined:  "normal", "double", and "full". 
In addition to this, the meaning of these attributes are also defined on the parameter level later in this configuration file. In other words, the "normal" precision for the parameter X might be 2 decimals while the "normal" precision for the parameter Z might be 5 decimals. All the precision attributes are  defined in the configuration file</td></tr>
<tr><td rowspan="9">postgis </td> <td>host</td> <td>The hostname of the PostGIS database. </td></tr>
<tr><td> port </td><td>The TCP port number used by the PostGIS database.</td></tr>
<tr><td>database</td><td>The name of the PostGIS database.</td></tr>
<tr><td> username</td><td>The username for the PostGIS database.</td></tr>
<tr><td>database</td><td>The name of the PostGIS database.</td></tr>
<tr><td> password </td><td>The password for the PostGIS database.</td></tr>
<tr><td>client encoding </td><td>The character encoding used by the PostGIS  client ("UTF8", etc.)</td></tr>
<tr><td> config_items</td><td>A list of config item names and the configuration information points to the actual table fields.</td></tr>
<tr><td> disable</td><td>Set to true to disable PostGIS shapes. Alternatively one can leave out the entire postgis section.</td></tr>
<tr><td rowspan="3">&lt;config_item_name&gt;</td> <td>schema</td> <td>The PostGIS schema name. </td></tr>
<tr><td> table </td><td>he PostGIS table name.</td></tr>
<tr><td>field</td><td>The PostGIS column name.</td></tr>
</table>

3. Test the plugin. The URL of the HTTP request contains parameters that have to be delivered to the TimeSeries plugin. For example, the following request fetches the temperature forecasted for the city of Helsinki:
```
http://hostname:8080/timeseries?format=debug&place=Helsinki&param=name,time,temperature
```
**Note:** Replace hostname with your host machine name, by localhost or by host-ip. This depends on where you have the container you are using.