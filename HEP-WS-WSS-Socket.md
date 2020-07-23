# __HOMER 7__ HEP SOCKET

![splitter](http://i.imgur.com/lytn4zn.png)

## Description
HEP Socket is another addition to cool features that Homer 7 offers.
Using WSS HEP socket one would be able to send pcap, logs from JS plugins running in the browser.

### Installation
To enable Hep socket inside heplify-server one needs to enable [param](https://github.com/sipcapture/heplify-server/blob/master/config/config.go#L11) inside `heplify-server.toml`restart heplify-server.

For further information please visit the [heplify-server](https://github.com/sipcapture/heplify-server) wiki.

<pre> HEPWSAddr  = "0.0.0.0:3000/ws"</pre>