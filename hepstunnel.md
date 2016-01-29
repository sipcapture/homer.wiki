<img src="https://camo.githubusercontent.com/cb8c0b32324fa9cd73f7e23a63797b5fb97c4bd0/687474703a2f2f692e696d6775722e636f6d2f466649323851762e706e67" width=100 />

# HEP Encrypted Tunnels

## Introduction
In this example we will setup a local **stunnel** instance for plain HEP agents to use and forward packets over an encrypted tunnel to a remote HOMER instance. Stunnel should be installed on both ends – it is avaialble from http://stunnel.org.

    NOTE: CaptAgent 4/6 fully supports SSL encryption and does not require a tunnel. 

<img src="http://i.imgur.com/1LTzUlU.png" />

# Server Side (Homer)

### Using a self-signed certificate:
<pre>
cd /etc/stunnel
openssl req -x509 -nodes -days 365 -newkey rsa:1024 -keyout stunnel.pem -out stunnel.pem
</pre>

##### Edit ```stunnel.conf``` with the following lines:
<pre>
cert = /etc/stunnel/stunnel.pem
setuid = stunnel4
setgid = stunnel4
pid = /tmp/stunnel.pid
debug = 7
output = stunnel.log
[hep_server]
client = no
accept = 9061
; address of your Kamailio/OpenSIPS HEP Socket
connect = 127.0.0.1:9060
</pre>

* start ```stunnel```

-------------------

### Using letsencrypt certificate:

Obtain a valid certificate using the [Letsencrypt.org](https://letsencrypt.org/howitworks/) procedure for your domain (ie: example.com)

On completion your certificates should be saved in path:
<pre>
/etc/letsencrypt/live/example.com/
</pre>

##### Edit ```stunnel.conf``` with the following lines:
<pre>
cert=/etc/letsencrypt/live/example.com/fullchain.pem
key=/etc/letsencrypt/live/example.com/privkey.pem
setuid = stunnel4
setgid = stunnel4
pid = /tmp/stunnel.pid
debug = 7
output = stunnel.log
[hep_server]
client = no
accept = 9061
; address of your Kamailio/OpenSIPS HEP Socket
connect = 127.0.0.1:9060
</pre>

* start ```stunnel```

-------------------

# Client Side (HEP Proxy)

### Create a certificate:
<pre>
cd /etc/stunnel
openssl req -x509 -nodes -days 365 -newkey rsa:1024 -keyout stunnel.pem -out stunnel.pem```
</pre>

##### Edit ```stunnel.conf``` with the following lines:
<pre>
cert =/etc/stunnel/stunnel.pem
pid = /tmp/stunnel.pid
setuid = stunnel4
setgid = stunnel4
debug=7
output=stunnel.log
client = yes
[my_client]
client = yes
; port where local plain HEP Capture Agents will connect
accept = 9060
; address of remote HOMER Instance
connect = hep.server:9061
</pre>

* start ```stunnel```

### Configure Agents
Configure your Capture Agents to send HEP packets to your local HEP proxy instance and verify they are delivered remotely to your HOMER instance.

 _Voila'!_