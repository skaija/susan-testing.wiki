# Queryengine does not work

When trying to test the container, the query below does not return anything but gives no error message either:
```
http://dev.dev.weatherproof.fi:8080/admin?what=qengine
```
1. Review file querydata.conf
```
less querydata.conf
```
2. Make sure to have the directory path defined as below:
```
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
```
