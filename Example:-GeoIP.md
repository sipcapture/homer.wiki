# __HOMER 5__ GEO IP

![splitter](http://i.imgur.com/lytn4zn.png)

## GEO IP Mapping
HOMER 5 supports mapping of IPs to Geo Points using Kamailio's geoip module and provides a map widget to show call event distribution over a given timerange.

### Installation
In order for the module to work, MaxMind database needs to be installed on the system:
- Install MaxMind
    - For Debian OS:
<pre> apt-get install geoip-database geoip-database-extra</pre>
    - For any other OS:
<pre>
mkdir /usr/share/GeoIP
cd /usr/share/GeoIP/
wget -N -q http://geolite.maxmind.com/download/geoip/database/GeoLiteCity.dat.gz
mv GeoLiteCity.dat.gz GeoIPCity.dat.gz
gunzip GeoIPCity.dat.gz
</pre>
- Configure MaxMind path in sipcapture kamailio.cfg
```
modparam("geoip", "path", "/usr/share/GeoIP/GeoIPCity.dat")
```

- Enable GEO support in sipcapture kamailio.cfg
```
#!define WITH_HOMER_GEO
```

- Disable ONLY_FULL_GROUP_BY in sql_mode in MySQL (5.7+)
Edit your ```my.cnf``` with the following parameter:
```
sql_mode = NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES 
```

### Test
<img src="http://i.imgur.com/4IdE1pg.png" />

