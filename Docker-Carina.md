# HOW-TO

## HOMER 5 on Rackspace/Carina

This guide will help you setup a test environment using a hosted Docker service using the free tier at Carina.

### Setup Steps

* Sign-Up for Rackspace Carina: https://getcarina.com

* Setup your system to use Carina: https://getcarina.com/docs/getting-started/getting-started-on-carina/

* Create Carina env
    * On the Carina Control Panel, click the Get Access button associated with your cluster and click Download File.
    * Save the zip file to a location on your computer. For example, the Downloads folder.
    * Unzip the file and cd to the new directory. For example, Downloads/mycluster
    * Configure the docker client, ie: "source docker.env"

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
    * Login as admin/test1234

* Connect a HEP Capture Agent
    * Captagent or other HEP Agent
         * Send HEP packets to tcp/udp HEP socket at ```AA.BB.CC.DD:9060```

- OR - 

* Connect a HEPGEN instance to inject sample packets
    * Follow HOW-TO at https://github.com/sipcapture/hepgen.js
    * Configure HEPGEN using your H5 docker public IP:PORT (```AA.BB.CC.DD:9060```)


