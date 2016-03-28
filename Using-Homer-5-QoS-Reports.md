# __HOMER 5__ 

![splitter](http://i.imgur.com/lytn4zn.png)

## MEDIA QoS Statistics & Reports
HOMER 5.0.5 and higher feature advanced RTCP/RTCP-XR/X-RTP-Stats analysis and reporting. The feature is automatically enabled when RTCP reports are found for matching SIP session(s).

When sufficient metrics are provided, a per-stream MOS is calculated and Charts presented.

#### Supported Reports
* RTCP SR (JSON)
* RTCP RR (JSON)
* RTCP-XR SIP Publish
* X-RTP-Stat SIP BYE/200OK

#### Supported HEP Agents
The following Agents are currently capable of reporting HEP/EEP RTCP packets:

|Agent||
|---|---|
| [CaptAgent 6](https://github.com/sipcapture/captagent) | _(rtcp_module)_ |
| [Asterisk 12+](https://github.com/sipcapture/homer/wiki/Examples%3A-Asterisk) | _(res_hep, hep_rtcp)_ |
| [RTPEngine](https://github.com/sipcapture/homer/wiki/Examples%3A-RTPEngine) | _(HEP Settings)_ | 


#### Example Output:
![](http://i.imgur.com/8xKbQ87g.png)