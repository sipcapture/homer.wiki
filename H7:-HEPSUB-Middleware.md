# HEPSUB

HOMER 7.7 does a lot of things for its users already, but there are cases where we need to get our own logic "in the loop" to provide users with argumented details about the traffic they are working with. To make this as easy as fun as possible, we have created `hepsub` - a simple mechanism to attach middleware APIs into the natural HOMER workflow.

## Authentication
In order to use HEPSUB you need to create an API key from the HOMER interface:
![image](https://user-images.githubusercontent.com/1423657/81498444-4a3dd400-92c5-11ea-84e8-5c08c6350032.png)


## Examples
* [hepsub-helloworld](https://github.com/sipcapture/hepsub) basic example
* [hepsub-cgrates](https://github.com/sipcapture/hepsub-cgrates) fetch CDR details from CgRates
* [hepsub-elastic](https://github.com/sipcapture/hepsub-elastic) fetch Logs from Elasticsearch
* [hepsub-voipmonitor](https://github.com/sipcapture/hepsub-voipmonitor) fetch RTP/CDRs from VoipMonitor

