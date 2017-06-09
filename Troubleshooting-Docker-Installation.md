# Queryengine does not work

When trying to test the container, the query below does not return anything but gives no error message either:
```
http://hostname:8080/admin?what=qengine
```
Note: Replace hostname with your host machine name, by localhost or by host-ip. This depends on where you have the container you are using.

1. Review file querydata.conf
```
less querydata.conf
```
2. Make sure to have the **hirlam_europe_surface** directory path defined as below:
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
3. Retest the issue