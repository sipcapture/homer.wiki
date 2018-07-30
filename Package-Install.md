![Logo](http://sipcapture.org/data/images/sipcapture_header.png)

# __HOMER 5__ 
This document provides guidance and details to get HOMER 5 installed using pre-built packages

![splitter](http://i.imgur.com/lytn4zn.png)
##### Choose your preferred installation method:
* [Pre-Built Packages](https://github.com/sipcapture/homer/wiki/Package-Install#-automated-installation-work-in-progress)
* [Self-Built Packages](https://github.com/sipcapture/homer/wiki/Package-Install#-build-custom-packages-advanced)

<br/>

> ##### If you use HOMER in production or for business, please kindly consider [supporting the project development and documentation with a donation](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=donation%40sipcapture%2eorg&lc=US&item_name=SIPCAPTURE&no_note=0&currency_code=EUR&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHostedGuest).

-------------------
<!--

## ![](http://i.imgur.com/UnrNUnZ.png) Automated Installation _(work in progress)_

*NOTE: The Installer/Packages are still a work in progress, please report issues using the main HOMER project tracker. Packages expect a vanilla/clean system!*

#### DEB: 
###### Debian 8, Ubuntu Server 15 (NEEDS TESTING)
A debian installer package is provided for assisted-installation in a two step process. Ignore missing dependencies, they will be addressed by the last command in the sequence below:
<pre>
wget https://cdn.rawgit.com/sipcapture/homer-installer/master/latest/homer-installer_5.0.5-1_amd64.deb
dpkg -i ./homer-installer_5.0.5-1_amd64.deb
apt-get -f install
</pre>

#### RPM: 
###### CentOS 7 (NEEDS TESTING)
A CentOS installer package is provided for assisted-installation. The installer might interactively prompt for mysql credentials during execution:
<pre>
yum -y install wget
wget http://dev.mysql.com/get/mysql57-community-release-el7-7.noarch.rpm
yum -y localinstall mysql57-community-release-el7-7.noarch.rpm
wget http://download.opensuse.org/repositories/home:/kamailio:/v4.4.x-rpms/CentOS_7/home:kamailio:v4.4.x-rpms.repo -O /etc/yum.repos.d/kamailio.repo
wget https://cdn.rawgit.com/sipcapture/homer-installer/master/latest/homer-installer-5.0.5-1.x86_64.rpm
yum install homer-installer-5.0.5-1.x86_64.rpm
</pre>






#### RPM: 
###### CentOS 6/7, RHEL 6/7
* Add our repository:

   * /etc/yum.repos.d/sipcapture.repo
<pre>
#bintray-sipcapture-homer-yum - packages by  from Bintray
[bintray-sipcapture-homer-yum]
name=bintray--sipcapture-homer-yum
baseurl=http://dl.bintray.com/sipcapture/homer-yum/$releasever/$basearch
gpgcheck=0
enabled=1
</pre>

-----------------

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

-->

<br/>

## ![](http://i.imgur.com/UnrNUnZ.png) Build Custom Packages _(advanced)_

If needed, HOMER packages can be manually built for each supported platform as follows:
##### RPM Build
```
sudo yum install -y git epel-release @Development
cd /usr/local/src/
sudo git clone https://github.com/sipcapture/homer.git
sudo chown $USER:$GROUP -R homer
cd homer
git submodule init
git submodule update --init --recursive
git submodule foreach git pull origin master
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
# Generate DEB Package
cd /usr/src
git clone https://github.com/lmangani/homer-installer
cd homer-installer
./generate_deb.sh
# Install DEB Package
dpkg -i ./homer-installer_5.0.5-1_amd64.deb
apt-get -f install
```

-------------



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