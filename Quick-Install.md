
<center><img src="http://i.imgur.com/Zd6tCxNh.png" width=500></center>

# __HOMER 5__ Setup
This document provides guidance, packages and details to get HOMER 5 installed

##### 7.0: Available for Docker Compose & Kubernetes
* [HOMER 5.9 +Prometheus](https://github.com/sipcapture/homer7-docker)

##### 5.9: Available for Docker Compose
Homer 5.9 is a hybrid version providing the 5.x interface alongside the 7.x Timeseries
* [HOMER 5.9 +Prometheus](https://github.com/sipcapture/heplify-server/tree/master/docker/hom5-hep-prom-graf)
* [HOMER 5.9 + InfluxDB](https://github.com/sipcapture/heplify-server/tree/master/docker/hom5-hep-influx)

##### 5.0: Choose your preferred installation method:
* [OpenSIPS Install Script](https://github.com/sipcapture/homer-installer/tree/opensips-2.3)
* [Kamailio Install Script](https://github.com/sipcapture/homer-installer)

* [Docker Image](https://github.com/sipcapture/homer/wiki/Docker-Install)
* [Puppet Module](https://github.com/giavac/giavac-homer)
* [Manual Installation](https://github.com/sipcapture/homer/wiki/Quick-Install#-manual-setup-from-source-advanced)


<br/>

> ##### If you use HOMER in production or for business, please kindly consider [supporting the project development and documentation with a donation](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=donation%40sipcapture%2eorg&lc=US&item_name=SIPCAPTURE&no_note=0&currency_code=EUR&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHostedGuest).


<img src="http://i.imgur.com/9AN08au.gif" width=100% height=50 >

### ![](http://i.imgur.com/UnrNUnZ.png) Installer Script __(OpenSIPS)__
"Quick and Dirty" installers and packages are available on the [homer-installer](https://github.com/sipcapture/homer-installer) repository

To setup on vanilla/netinstall Debian8/CentOS7 simply execute:
```
bash <( curl -s https://raw.githubusercontent.com/sipcapture/homer-installer/opensips-2.3/homer_installer.sh )
```
__NOTE: Manual system and database [optimization and memory settings](https://github.com/sipcapture/homer-api/blob/master/examples/mysql/sipcapture.cnf) might be required!__


### ![](http://i.imgur.com/UnrNUnZ.png) Installer Script __(Kamailio)__
"Quick and Dirty" installers and packages are available on the [homer-installer](https://github.com/sipcapture/homer-installer) repository

To setup on vanilla/netinstall Debian8/CentOS7 simply execute:
```
bash <( curl -s https://cdn.rawgit.com/sipcapture/homer-installer/master/homer_installer.sh )
```
__NOTE: Manual system and database [optimization and memory settings](https://github.com/sipcapture/homer-api/blob/master/examples/mysql/sipcapture.cnf) might be required!__





<img src="http://i.imgur.com/9AN08au.gif" width=100% height=50 >


###  ![](http://i.imgur.com/UnrNUnZ.png) Manual Setup from Source _(advanced)_

**Warning!** The Manual Setup procedure requires ability to carefully read and interpret technical instructions, possession of linux skills, basic understanding of our solution and software elements in order to be executed, and goodwill - If you are not sure, please use one of our ready packages instead.

##### ![](http://i.imgur.com/utpYKik.png) GIT Setup
```
$ git clone https://github.com/sipcapture/homer-api
$ git clone https://github.com/sipcapture/homer-ui
```
-------------

* System Requirements:
	- Apache2 or nginx 
	- PHP-5, MySQL + InnoDB (barracuda) _( >= 5.6)_
	- Kamailio + sipcapture 
	- Homer-API + Homer-UI

* Remote Requirements:
	- HEP3 Capture Agent
		- [CaptAgent](https://github.com/sipcapture/captagent)
			- If you plan capture traffic on same machine as Kamailio, do not use raw_socket in Kamailio instead use CaptAgent and send data via HEP, otherwise your packets will be out of order
		- [Kamailio](https://github.com/kamailio/kamailio), [OpenSIPS](http://opensips.org/), [FreeSwitch](http://freeswitch.org/), [Asterisk](http://www.asterisk.org/)

* Special Charts Requirements: (Dangerous Demo, ElasticSearch)
	- InfluxDB
	- ElasticSearch

#### Locations

* $WEB: Homer web folder
* $GIT: Git source clone folder

#### Components

##### HOMER:

* Clone repository of [Homer-API](https://github.com/sipcapture/homer-api)
	 
	 ```# git clone https://github.com/sipcapture/homer-api.git```
		
* Clone repository of [Homer-UI](https://github.com/sipcapture/homer-ui)
	 
	 ```# git clone https://github.com/sipcapture/homer-ui.git```

##### HTTP Server:
* Create a folder for HOMER vhost _(```$WEB```)_
* Configure Apache2 (or nginx) for HOMER vhost _(see ```$GIT/homer-api/examples/web/```)_
* Enable mod rewrite
   * Your host MUST support ```AllowOverride All``` or your Homer API won't respond
* Install Homer 5 web components
	* Copy HOMER-UI Contents to vhost directory  _(```$WEB```)_
		* Make sure store/dashboard writable by Apache
	* Copy HOMER-API/api directory to vhost directory  _(```$WEB/api```)_


##### MYSQL:
* Create MySQL databases:
	* create database homer_data
           * _```mysql -u root < $GIT/homer-api/sql/mysql/homer_databases.sql```_
	* create database homer_data
           * _```mysql -u root < $GIT/homer-api/sql/mysql/homer_user.sql```_
* Create MySQL tables:
	* create database homer_data
           * _```mysql -u root homer_data < $GIT/homer-api/sql/mysql/schema_data.sql```_
	* create database homer_configuration
           * _```mysql -u root homer_configuration < $GIT/homer-api/sql/mysql/schema_configuration.sql```_
	* create database homer_statistic
           * _```mysql -u root homer_statistic < $GIT/homer-api/sql/mysql/schema_statistic.sql```_
	* create sipcapture user with access rights on new databases

* Configure HOMER-API:
	* Move example file ```$GIT/homer-api/api/preferences_example.php``` to ```$WEB/api/preferences.php```
	* Move example file ```$GIT/homer-api/api/configuration_example.php``` to ```$WEB/api/configuration.php```
	* Edit ```$WEB/configuration.php``` with the required Database access details
	    * NOTE: don't forget install ```php5-mysql``` (pdo driver)

* Configure & Install rotation script:
	* Depends on what Database you choose(mysql or postgres) you need to install rotation scripts from https://github.com/sipcapture/homer-api/tree/master/scripts/mysql
	* Copy and ```chmod +x``` the scripts/ChoosenDatabase (e.g `scripts/mysql`) directory on your system (ie: `/opt/sipcapture/`)
	* Configure Database credentials in the rotation.ini based on your system
	* Add rotation script to cron once a day _(scripts/DB/homer_DB_rotate)_ at low traffic time

        crontab -e -u root:
        
	```30     3     *     *     *       /opt/sipcapture/homer_mysql_rotate > /dev/null 2>&1```

	or as file /etc/cron.d/sipcapture:
	
	```30     3     *     *     *     root  /opt/sipcapture/homer_mysql_rotate > /dev/null 2>&1```

	N.B. please run homer_DB_rotate manual before send traffic to homer. The script should create capture tables also for current day.
	
##### KAMAILIO:
* Clone and Install Kamailio

		# git clone --depth 1 https://github.com/kamailio/kamailio kamailio
		# cd kamailio; make FLAVOUR=kamailio include_modules="db_mysql sipcapture pv textops rtimer xlog sqlops htable sl siputils" cfg
		# make all && make install

		
* Copy and Customize the provided sipcapture specific _```kamailio.cfg```_

		# cp homer-api/examples/sipcapture/sipcapture.kamailio /usr/local/etc/kamailio/kamailio.cfg
		
* Start Kamailio
	* Start a remote Capture Agent to send HEP packets to the selected HEP socket


-----------------

#### Login to Homer-UI

* Login to Homer-UI using default user
	* admin / test123
           * see defaults in ```$GIT/homer-api/sql/schema_configuration.sql```

#### Configure Homer-UI

* Import the Example _Admin Dashboard_ and customize Nodes, Users, Aliases
	* _homer-api/examples/dashboards/_1430318378410.json_
* Import the _SIP Search Dashboard_ and perform a test search
	* _homer-api/examples/dashboards/_1431943495.json_

* Configure Admin > Nodes to point to your MySQL instance(s) w/ actual authentication details


---------------------



## Enjoy Homer5!

Where is everything? Things moved around in Homer 5 - [Get started here](https://github.com/sipcapture/homer/wiki/Using-Homer-5)

![H5_dash](http://i.imgur.com/CT1BBGD.png)

## Professional Support
For remote support, installations, customization or commercial requests please contact: support@sipcapture.org

For community updates, user discussion and experience exchange please join our users   [Mailing-List](https://groups.google.com/forum/#!forum/homer-discuss)

[![HomerFlow](http://i.imgur.com/U7UBI.png)](http://sipcapture.org)

##### HOMER's [Captagent](http://github.com/sipcapture/captagent) is now also available on [Github](http://github.com/sipcapture/captagent)


## Developers and Contributors
Contributors and Contributions to our project are always welcome! If you intend to participate and help us improve HOMER by sending patches, we kindly ask you to sign a standard [CLA (Contributor License Agreement)](http://cla.qxip.net) which enables us to distribute your code alongside the project without restrictions present or future. It doesn’t require you to assign to us any copyright you have, the ownership of which remains in full with you. Developers can coordinate with the existing team via the [homer-dev](http://groups.google.com/group/homer-dev) mailing list. If you'd like to join our internal team and volounteer to help with the project's many needs, feel free to contact us anytime!




### License & Copyright

*Homer components are released under GNU AGPLv3 license*

*Captagent is released under GNU GPLv3 license*

*(C) 2008-2015 [SIPCAPTURE](http://sipcapture.org) & [QXIP BV](http://qxip.net)*

----------

##### If you use HOMER in production, please consider supporting the project with a [Donation](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=donation%40sipcapture%2eorg&lc=US&item_name=SIPCAPTURE&no_note=0&currency_code=EUR&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHostedGuest)

[![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=donation%40sipcapture%2eorg&lc=US&item_name=SIPCAPTURE&no_note=0&currency_code=EUR&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHostedGuest)