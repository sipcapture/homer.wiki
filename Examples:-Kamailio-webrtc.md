![](https://static.opentok.com/img/webrtc_logo.gif)
![](http://kb.asipto.com/images/kamailio.jpg)

# OBSOLETED
Do not use this with HOMER 7

## Troubleshooting webRTC/WS/WSS in Kamailio

#### Kamailio SIP Signaling + WSS Logs w/ Correlation

Create a custom log stream for WS/WSS in ```/var/log/homerwss.log``` in kamailio.cfg:

```
...

    if (proto == WS || proto == WSS) {
        setflag(SRC_WS);
        xlog("L_INFO", "homerwss CID: [$ci], SIP: Method: $rm, CSEQ: $cs, RU: $rU, WSS Request:  RM: $var(wss_rm), RU: $var(wss_ru), UAC: $var(wss_uac), Connection: $var(wss_connection), Upgrade: $var(wss_upgrade), Origin: $var(wss_origin),  Host: $var(wss_host), Sec_Proto: $var(wss_sec_proto),  Sec-Key: $var(wss_sec_key), WS_VERSION: $var(wss_sec_version)");
    }

    sip_trace();
    setflag(22);

...
``` 

#### HEPipe.js Configuration
Configure [hepipe.js](https://github.com/sipcapture/homer/wiki/Examples%3A-hepipe.js) to monitor ```/var/log/homerwss.log``` and extract the Correlation ID using regex:
```
var config = {
        // Address and Port of your HEP Server
        HEP_SERVER: '192.168.0.200',
        HEP_PORT: 9060,
        // the HEP ID and Authentication for this Agent
        HEP_ID: '2099',
        HEP_AUTH: 'HEProcks',
        // the Logfiles to monitor
        LOGS: [
                {
                  tag : 'rtc',
                  host : 'WSS',
                  pattern: 'CID: \\[(.*)\\]', // escape backslashes!
                  path : '/var/log/homerwss.log'
                }
              ]
};
```