# RTPPROXY + HEP

> RTPproxy is a high-performance software proxy for RTP streams that can work together with Sippy B2BUA, Kamailio, OpenSIPS and SER.

[RTPProxy](https://www.rtpproxy.org/) can natively send HEP RTCP Reports _(HEP type 5)_ for relayed streams

### Module Configuration Parameters:
Create _(or extend)_ the optional configuration file containing the required settings:
```
modules {
   rtpp_acct_rtcp_hep {
       load = ../modules/acct_rtcp_hep/.libs/rtpp_acct_rtcp_hep.so
       capt_host  = HEP_SERVER_IP
       capt_port  = 9060
       capt_ptype = udp
       capt_id = 101
   }
}
```

Include the saved configuration in your RTPProxy arguments using the config parameter:
```
RTPPROXY_ARGS="--config path/to/rtpp_acct_rtcp_hep.conf"
```

Further examples can be found in the [RTPProxy test coverage](https://github.com/sippy/rtpproxy/blob/master/tests/acct_rtcp_hep/basic.conf)