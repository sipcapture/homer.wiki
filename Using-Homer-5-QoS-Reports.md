# __HOMER 5__ 

![splitter](http://i.imgur.com/lytn4zn.png)

## MEDIA QoS Statistics & Reports
HOMER 5.0.5 and higher feature advanced RTCP/RTCP-XR/X-RTP analysis and reporting with SIP Correlation.

The features in automatically enabled and provided when RTCP reports are found for SIP sessions.

### Supported Reports
* RTCP SR (JSON)
* RTCP RR (JSON)
* RTCP-XR SIP Publish
* X-RTP-Stat SIP BYE/200OK

### Supported Agents
The following HEP-RTCP Agents are currently capable of reporting RTCP packets required for analysis:

* CaptAgent 6+ _(rtcp_module)_
* Asterisk 12+ _(res_hep, hep_rtcp)_
* RTPEngine _(HEP Settings)_

### Example Output:
![](http://i.imgur.com/8xKbQ87g.png)