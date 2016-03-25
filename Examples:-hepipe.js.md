# HEPipe.js
##### HEP Enabled Log harvester for Node.js

<img src="http://i.imgur.com/74Gswvq.gif" />

[HEPipe.js](https://github.com/sipcapture/hepipe.js) is a sipcapture tool to monitor files, extract and ship arbitrary rows _(logs, events, cdrs, etc)_ with correlation_id to a HEP server such as [HOMER](https://github.com/sipcapture/homer) or [PCAPTURE](http://pcapture.com) using [HEP](http://hep.sipcapture.org) Type _100_

* Status: Experimental

### Install
<pre>
git clone https://github.com/sipcapture/hepipe.js
cd hepipe.js
npm install
</pre>

### Configure
Edit application parameters for HEP and LOGS monitoring in ```config.js```

Each LOGS item defines a log path and a _(regex)_ rule to match/extract the proper correlation ID from rows

<img src="http://i.imgur.com/CbASvM3.png" />

---------------------

#### Example Log: NGCP/Kamailio
Let's take the following Kamailio logline containing a Call-ID (ID=) as example:

```
Nov 19 22:05:36 ams2 /usr/sbin/kamailio[1067]: INFO: Sending reply, fs='udp:127.0.0.1:5060' - ID=11876453@127.0.1.1
```

* Regex Filter: ```ID=([^&]\\S*)```
* Correlation ID: ```11876453@127.0.1.1```

Resulting config.js:

```
var config = {
        
        // Address and Port of your HEP Server
        HEP_SERVER: 'homer.ip.addr',
        HEP_PORT: 9060,
        HEP_ID: '2001',
        HEP_AUTH: 'null',
        LOGS: [
                {
                  tag : 'ngcp', // unique id
                  host : '127.0.0.1', // host address
                  pattern: 'ID=([^&]\\S*)', // escaped regex
                  path : '/var/log/syslog' // path to logfile
                }
              ]
};
```

----------

### Start Hepipe-js
<pre>
npm run forever
</pre>

----------

#### Example Logs in HOMER 5
![](http://i.imgur.com/ztmTUFr.png)

For more information visit the [hepipe.js](https://github.com/sipcapture/hepipe.js) repository.