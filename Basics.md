[![HOMER](https://camo.githubusercontent.com/c287bf83f8d5969635b5bed047a3e70854bc1840/687474703a2f2f736970636170747572652e6f72672f646174612f696d616765732f736970636170747572655f6865616465722e706e67)](http://sipcapture.org)

# HOMER Basics

## What is HOMER?
_HOMER_ is really as a set of individual open-source software components, providing for a complete IP telephony capture suite and integrated monitoring appliance. 

At the core of HOMER is [Kamailio](http://kamailio.org), providing the solid core building blocks of the capture solution via its functions and modules. HOMER Project's [Sipcapture](http://kamailio.org/docs/modules/4.0.x/modules/sipcapture) module specifically enables Kamailio to become _"HOMER"_ and capture SIP messages in different modes:

* Homer Encapsulation Protocol  _(HEP v1, v2, v3)_
* IPIP encapsulation _(ETHHDR+IPHDR+IPHDR+UDPHDR)_
* Monitoring/mirroring port _(RAW SIP)_

---------

In a HOMER eco-system there are two main actors:

* __Capture Agent__(s):<br>
The Capture Agents sniff, filter and mirror SIP Packets at the source interfaces and deliver them to a Capture Server using one of the available transport methods _(HEP, IPIP, etc)_ for processing. The Capture Agent role can either be covered by a software element _(integrated or external)_ running on an existing voice platform supporting HEP _(ie: Kamailio, FreeSwitch, Asterisk, etc)_ or using a dedicated agent _([CaptAgent](https://github.com/sipcapture/captagent))_ in parallel to the platform or using a dedicated instance with access to the mirrored traffic.

* __Capture Server__(s):<br>
The Capture Server receives, stores and analyzes packets received by _Capture Agents_ or RAW Interfaces based on its configuration, and provides access to the archived data and statistics via API and Web UI to authenticated users. The Capture Server role is covered by [Kamailio](http://kamailio.org) + [Sipcapture](http://kamailio.org/docs/modules/4.0.x/modules/sipcapture) module and [webHomer](https://github.com/sipcapture/homer/) interface. This core element is meant to be deployed in a protected/secure environment.

<br>
![Diagram](http://sipcapture.org/data/images/sipcapture_archi.png)
