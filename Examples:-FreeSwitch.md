![FreeSwitch](http://i.imgur.com/gylbBjz.png)
## FreeSWITCH Capture Agent

Freeswitch ships with an integrated HEP Capture Agent designed to work with HOMER

### Global Configuration
To enable HEP capturing, open sofia.conf.xml and set capture-server param

```
<param name="capture-server" value="udp:192.168.0.1:9060"/>
```
open internal.xml and change sip-capture param to "yes"
```
<param name="sip-capture" value="yes"/>
```
*note: the ip address and port must be same as the listen param in your kamailio.cfg*

----

To enable/disable the HEP agent on demand, you can use CLI commands:
```
freeswitch@fsnode04> sofia global capture on
 
+OK Global capture on
freeswitch@fsnode04> sofia global capture off
 
+OK Global capture off
```

### Profile Configuration

You can choose to activate HEP capturing only for a specific profile:
```
freeswitch@fsnode04> sofia profile internal capture on
 
Enabled sip capturing on internal

freeswitch@fsnode04> sofia profile internal capture off
 
Disabled sip capturing on internal
``` 
