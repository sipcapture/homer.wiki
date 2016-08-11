# HOW-TO

#### HOMER 5 on Docker

<img src="https://camo.githubusercontent.com/fa828ea477eadd7e17a7814bae9946fea34e4c8b/687474703a2f2f692e696d6775722e636f6d2f566958634741442e706e67" width=200> 

HOMER 5 is available as an official _(although still experimental)_ [Docker image](https://github.com/qxip/homer-docker) delivering a self-contained and extensible capture server container with no dependencies, useful for development and experimenting and easy to upgrade and manage.

#### Docker on Carina


<img src="https://8d8dcdd952aa2708c2ff-519cda130c91226e76017ae910bdb276.ssl.cf1.rackcdn.com/carina-horizontal-color-40px-2fa49d2e98e08824df213956420e198bb73cc83c02aafa1bf8fab8a54732f03a.svg">

Carina by Rackspace provides a “zero infrastructure” hosted container environment, where users no longer worry about building, managing, and updating their container environment.

###### DISCLAIMER: 
This experimental guide is is not way connected to or endorsed by Rackspace and only leverages their free service tier. Carina is currently a BETA product and not yet suitable for production usage.

--------

### Setup Steps

This simple guide will get an HOMER 5 Capture server installed using Docker/Carina

#### Capture Server

* Sign-Up for Rackspace Carina: https://getcarina.com

* Setup your system to use Docker and Carina using the provided [guide](https://getcarina.com/docs/getting-started/getting-started-on-carina)

* Create your first cluster w/ auto-scaling from the Carina Control Panel

* Download & Use Carina ```env```
    * On the Carina Control Panel, click the Get Access button associated with your cluster and click Download File.
    * Save the zip file to a location on your computer. For example, the Downloads folder.
    * Unzip the file and cd to the new directory. For example, Downloads/mycluster
    * Configure the docker client, ie:  ```source docker.env```

* Create your Homer5 container

```
	# docker run -tid --name homer5 -p 80:80 -p 9060:9060/udp -p 9060:9060/tcp qxip/homer-docker
	# docker ps

	docker ps
	CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS                                                                               NAMES
	9d29a7d1e1e0        qxip/homer-docker   "/run.sh"           13 hours ago        Up 13 hours         AA.BB.CC.DD:80->80/tcp, AA.BB.CC.DD:9060->9060/tcp, AA.BB.CC.DD:9060->9060/udp   0c0f7939-5ab9-401e-af63-ce8728221d0b-n1/homer5
```

* Connect to Homer 5 UI
    * Point your browser at ```http://AA.BB.CC.DD:80```
    * Login as admin/test123

<img src="https://camo.githubusercontent.com/f7dfc8a44f4c51dabcc85e7e245636d362ef4baf/687474703a2f2f692e696d6775722e636f6d2f593144777630502e706e67">
-------------

#### Capture Agents

In order to make HOMER useful, you need data - Get your capture engines started:

* Connect a HEP Capture Agent
    * [Captagent](https://github.com/sipcapture/captagent) or other HEP Agent
         * Send HEP packets to tcp/udp HEP socket at ```AA.BB.CC.DD:9060```

    - OR - 

* Connect a [HEPGEN](https://github.com/sipcapture/hepgen.js) instance to inject sample packets
    * Follow HOW-TO at https://github.com/sipcapture/hepgen.js
    * Configure [HEPGEN](https://github.com/sipcapture/hepgen.js) with your H5 docker public IP:PORT (```AA.BB.CC.DD:9060```)

----------

### Validate Setup
If all steps were successful, you should have a fully functional HOMER 5 instance running on Carina - remember their services are still in BETA so read the fineprint carefully before opening issues about HOMER ;)

<img src="https://camo.githubusercontent.com/13ae0a457befc2755488c866da3f769a1a006deb/687474703a2f2f692e696d6775722e636f6d2f5a3378596244682e706e67" >

----------

### Upgrades & Non-Volatile Data

To run Homer 5 docker without dropping all settings and data on each upgrade, map the mysql location to a volume when launching the docker instance:
<pre>
	# docker run -tid --name homer5 -v /tmp/homermysql/:/var/lib/mysql -p 80:80 -p 9060:9060/udp -p 9060:9060/tcp qxip/homer-docker 
</pre>
* Create your Homer5 container

    * Pull the latest image
<pre>
	# docker pull qxip/homer-docker
</pre>

    * Stop and Remove the running container
<pre>
	# docker stop homer5
	# docker rm homer5
</pre>

    * Launch a new container using the latest image
<pre>
	# docker run -tid --name homer5 -v /tmp/homermysql/:/var/lib/mysql -p 80:80 -p 9060:9060/udp -p 9060:9060/tcp qxip/homer-docker 
</pre>

### Troubleshooting

In case of issues with the HOMER 5 settings please consult the [HOMER 5 wiki](https://github.com/sipcapture/homer/wiki)

In case of issues managing the Carina docker containers please consult the official [troubleshooting guide](https://getcarina.com/docs/troubleshooting/common-problems/) from Carina

In case of issues with docker client/server version when using carina, try the following on the client side:
```
export DOCKER_API_VERSION=1.22
```
