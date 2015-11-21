# ![](http://www.asterisk.org/sites/asterisk/themes/asterisk/logo.png)


Asterisk 12+ ships with HEP encapsulation support (res_hep) and is able to natively mirror its packets to a SIPCAPTURE Collector such as HOMER. Enabling the HEP feature is as simple as configuring ```/etc/asterisk/hep.conf```

Once configured and enabled, the module will begin forwarding all handled SIP packets to HOMER for handling.

### Example Configuration:
<pre>
/etc/asterisk/hep.conf

;
; res_hep Module configuration for Asterisk
;

; All settings are currently set in the general section.
[general]
<b>enabled = yes </b>
; Enable/disable forwarding of packets to a
; HEP server. Default is "yes".
<b>capture_address = 10.0.0.1:9060 </b>
; The address of the HEP capture server.
<b>capture_password = foo </b>
; If specified, the authorization passsword
; for the HEP server. If not specified, no
; authorization password will be sent.
<b>capture_id = 1234 </b>
; A unique integer identifier for this
; server. This ID will be embedded sent
; with each packet from this server.
</pre>