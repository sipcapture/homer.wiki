# __HOMER 5__ 

![splitter](http://i.imgur.com/lytn4zn.png)

## MEDIA QoS Statistics & Reports
HOMER 5.0.5 and higher feature advanced RTCP/RTCP-XR/X-RTP-Stats analysis and reporting. The feature is automatically enabled when RTCP reports are found for matching SIP session(s).

When sufficient metrics are provided, a per-stream MOS is calculated and Charts presented.

#### Supported Reports
* RTCP SR (JSON)
* RTCP RR (JSON)
* RTCP-XR SIP Publish
* X-RTP-STAT SIP BYE/200OK

#### Supported HEP Agents
The following Agents are currently capable of reporting HEP/EEP RTCP packets:

|Agent|Notes|
|---|---|
| [CaptAgent 6](https://github.com/sipcapture/captagent) | _rtcp_module_ |
| [Asterisk 12+](https://github.com/sipcapture/homer/wiki/Examples%3A-Asterisk) | _res_hep, hep_rtcp_ |
| [RTPEngine](https://github.com/sipcapture/homer/wiki/Examples%3A-RTPEngine) | _HEP Settings_ | 


#### Example Output:
![](http://i.imgur.com/8xKbQ87g.png)