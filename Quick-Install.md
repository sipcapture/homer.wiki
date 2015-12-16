![Logo](http://sipcapture.org/data/images/sipcapture_header.png)

# __HOMER 5__ _RC2_
This document provides guidance, packages and details to get HOMER 5 installed

##### Choose your preferred installation method:
* [Pre-Built Packages](https://github.com/sipcapture/homer/wiki/Quick-Install#-automated-installation-work-in-progress)
* [Self-Built Packages](https://github.com/sipcapture/homer/wiki/Quick-Install#-build-custom-packages-advanced)
* [Self-Built Packages kickstarter](https://github.com/sipcapture/homer/wiki/Quick-Install#-build-custom-packages-advanced-kickstarter)
* [Manual Installation](https://github.com/sipcapture/homer/wiki/Quick-Install#-manual-setup-from-source-advanced)
* [Docker Image](https://github.com/sipcapture/homer/wiki/Quick-Install#-docker-images-experimental)

<br/>

> ##### If you use HOMER in production or for business, please kindly consider [supporting the project development and documentation with a donation](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=donation%40sipcapture%2eorg&lc=US&item_name=SIPCAPTURE&no_note=0&currency_code=EUR&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHostedGuest).

-------------------

## ![](http://i.imgur.com/UnrNUnZ.png) Automated Installation _(work in progress)_
Ready Packages are provided as DEB _(Debian7/8, Ubuntu)_ and RPM _(CentOS6/7, RHEL)_ 

*NOTE: This RC is still a work in progress in terms of packaging. Packages expect a vanilla/clean system!*


#### RPM: 
###### CentOS 6/7, RHEL 6/7
* Add our repository:

<pre>
curl https://bintray.com/sipcapture/homer-yum/rpm -o /etc/yum.repos.d/sipcapture.repo
</pre>
Install Kamailio v.4.3.x repo:
<pre>
curl http://download.opensuse.org/repositories/home:/kamailio:/v4.3.x-rpms/CentOS_&lt;YOUR_CENTOS_VERSION&gt;/home:kamailio:v4.3.x-rpms.repo -o /etc/yum.repos.d/kamailio.repo

</pre>
Enable EPEL + MySQL Community:
<pre>
sudo yum install -y epel-release https://dev.mysql.com/get/mysql57-community-release-el&lt;YOUR_CENTOS_VERSION&gt;-7.noarch.rpm</pre>
</pre>
Choose your flavour: <br><br>
  * HOMER + nginx: <pre>sudo yum install -y homer-nginx</pre>
  * HOMER + httpd: <pre>sudo yum install -y homer-httpd</pre>

------------------

#### DEB: 
###### Debian 7/8, Ubuntu Server 14.04
<pre>
{coming soon!}
</pre>



<img src="http://i.imgur.com/w0BpOpM.png?1"/> If package installation succeeded, _you're done_! <br/>
* Skip directly to [Using Homer 5](https://github.com/sipcapture/homer/wiki/Using-Homer-5)

<br/>

## ![](http://i.imgur.com/UnrNUnZ.png) Build Custom Packages _(advanced)_

If needed, HOMER packages can be manually built for each supported platform as follows:
##### RPM Build
```
sudo yum install -y git epel-release @Development
cd /usr/local/src/
sudo git clone -b homer5 https://github.com/sipcapture/homer.git
sudo chown $USER:$GROUP -R homer
cd homer
git submodule init
git submodule update
autoreconf -if
mkdir -p build
cd build
../configure --enable-rpm
make setup.sh
export PATH=/usr/local/bin:/usr/local/sbin:/bin:/sbin:/usr/bin:/usr/sbin:/root/bin
sudo ./setup.sh
```
###### CentOS 7
```
make centos-7-x86_64.homer.rpm
```
###### CentOS 6
```
make centos-6-x86_64.homer.rpm
```
-------------
##### DEB Build
```
sudo apt-get install git build-essential autoconf -y
cd /usr/src/
git clone -b homer5 https://github.com/sipcapture/homer.git
cd homer
git submodule init
git submodule update
autoreconf -if
mkdir -p build
cd build
../configure --enable-deb
make setup.sh
export PATH=/usr/local/bin:/usr/local/sbin:/bin:/sbin:/usr/bin:/usr/sbin:/root/bin
sudo ./setup.sh
```
###### Debian 8 (Jessie)
```
make debian-jessie-x86_64.homer.deb
```

-------------

## ![](http://i.imgur.com/UnrNUnZ.png) Build Custom Packages _(advanced)_ kickstarter
```
###### CentOS 7 only
```
Get [CentosOS 7 x86_64 NetInstall ISO](http://mirror.yandex.ru/centos/6/isos/x86_64/CentOS-6.7-x86_64-netinstall.iso).

In first installation menu go to item "Install", press "tab" key and add following parameter to parameter list:
ks=https://raw.githubusercontent.com/sipcapture/homer/homer5/centos-7-build-env.ks

Also you may need to add some network parameters to make Anaconda installer be able to access kickstart configuration file from the net.

After installation will be compleated, please, log in with root account and password a1s2d3QWE! (with "!" at the end)

Run /root/make-build-env script.

Now you may build packages with: 
```
make centos-7-x86_64.homer.rpm
```
or
```
make centos-6-x86_64.homer.rpm
```

-------------

###  ![](http://i.imgur.com/UnrNUnZ.png) Manual Setup from Source _(advanced)_

**Warning!** The Manual Setup procedure requires ability to carefully read and interpret technical instructions, possession of linux skills, basic understanding of our solution and software elements in order to be executed, and goodwill - If you are not sure, please use one of our ready packages instead.

##### ![](http://i.imgur.com/utpYKik.png) GIT Setup
All projects required to build HOMER can be downloaded as submodules from our master repository
```
$ git clone -b homer5 https://github.com/sipcapture/homer.git
$ cd homer
$ git submodule init
$ git submodule update
```
-------------

* Sytem Requirements:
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
           * _```mysql -u root < $GIT/homer-api/sql/homer_databases.sql```_
	* create database homer_data
           * _```mysql -u root < $GIT/homer-api/sql/homer_user.sql```_
* Create MySQL tables:
	* create database homer_data
           * _```mysql -u root homer_data < $GIT/homer-api/sql/schema_data.sql```_
	* create database homer_configuration
           * _```mysql -u root homer_configuration < $GIT/homer-api/sql/schema_configuration.sql```_
	* create database homer_statistic
           * _```mysql -u root homer_statistic < $GIT/homer-api/sql/schema_statistic.sql```_
	* create sipcapture user with access rights on new databases

* Configure HOMER-API:
	* Move example file ```$GIT/homer-api/api/preferences_example.php``` to ```$WEB/api/preferences.php```
	* Move example file ```$GIT/homer-api/api/configuration_example.php``` to ```$WEB/api/configuration.php```
	* Edit ```$WEB/configuration.php``` with the required Database access details
	    * NOTE: don't forget install ```php5-mysql``` (pdo driver)

* Configure & Install rotation script:
	* Copy and ```chmod +x``` the scripts/ directory on your system _(ie: /opt/sipcapture/)_
	* Configure Database credentials in both perl scripts based on your system
	* Add rotation script to cron once a day _(scripts/homer_rotate)_ at low traffic time

        crontab -e -u root:
        
	```30     3     *     *     *       /opt/sipcapture/homer_rotate > /dev/null 2>&1```

	or as file /etc/cron.d/sipcapture:
	
	```30     3     *     *     *     root  /opt/sipcapture/homer_rotate > /dev/null 2>&1```

	N.B. please run homer_rotate manual before send traffic to homer. The script should create capture tables also for current day.
	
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


###  ![](http://i.imgur.com/UnrNUnZ.png) Docker Images _(experimental)_
Status:

* Beta Container - Testing Needed!
 
### Pull latest
```
docker pull qxip/homer-docker
```

### Run latest
```
docker run -tid --name homer5 -p 80:80 -p 9060:9060 qxip/homer-docker
```

### Local Build & Test
```
git clone https://github.com/QXIP/homer-docker; cd homer-docker
docker build --tag="QXIP/homer-docker:local" ./
docker run -t -i QXIP/homer-docker:local
```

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