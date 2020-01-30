

# __HOMER__ Setup
This document provides guidance, packages and details to get HOMER installed & running

_WIP: CURRENTLY BEING UPDATED FOR HOMER 7.7.x_

1. [Manual Install](#manual-install) _(easy)_
2. [Quick Install](#quick-install) _(easier)_
3. [Docker Install](#docker-install) _(easiest)_


-----------------

## Manual Install:

### Debian
Install the `sipcapture `repository for Debian Stretch:
```
curl -s https://packagecloud.io/install/repositories/qxip/sipcapture/script.deb.sh | sudo bash
```
Install the latest package
###### HOMER/HEP Agent
  * `apt install heplify`
###### HOMER/HEP Server
  * `apt install heplify-server`
  * `apt install homer-app`


### CentOS
Install the `sipcapture `repository for CentOS/EL 7:
```
curl -s https://packagecloud.io/install/repositories/qxip/sipcapture/script.rpm.sh | sudo bash
```

###### HOMER/HEP Agent
  * `yum install heplify`
###### HOMER/HEP Server
  * `yum install heplify-server`
  * `yum install homer-app`


### Quick Configuration
  * Configure Homer Capture Server
    `/opt/heplify-server/heplify-server.toml`
    * [Example Configuration](https://github.com/sipcapture/heplify-server/blob/master/example/homer7_config/heplify-server.toml)
    * Configure DB connectors
      * Postgres
      * Loki _(optional)_
      * Prometheus Metrics Endpoint
  * Configure Homer Application 
    `/usr/local/homer/etc/webapp_config.json`
    * [Example Configuration](https://github.com/sipcapture/homer-app/blob/master/etc/webapp_config.json)
    * Configure DB connectors
      * Postgres
      * Prometheus API _(optional)_
      * InfluxDB API _(optional)_
      * Loki API _(optional)_

-----------------

## Quick Install:
A script is provided to deploy the baseline elements with minimal interaction on a vanilla server:
[https://github.com/sipcapture/homer-installer](https://github.com/sipcapture/homer-installer)

-----------------

## Docker Install:
A set of `docker-compose` bundles is provided to bootstrap a full Homer 7.7 deployment including optional elements:
[https://github.com/sipcapture/homer7-docker](https://github.com/sipcapture/homer7-docker/tree/7.7/heplify-server)

-----------------


*(C) 2008-2020 [SIPCAPTURE](http://sipcapture.org) & [QXIP BV](http://qxip.net)*

----------

##### If you use HOMER in production, please consider supporting the project with a [Donation](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=donation%40sipcapture%2eorg&lc=US&item_name=SIPCAPTURE&no_note=0&currency_code=EUR&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHostedGuest)

[![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=donation%40sipcapture%2eorg&lc=US&item_name=SIPCAPTURE&no_note=0&currency_code=EUR&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHostedGuest)