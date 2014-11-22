# ORACLE/ACME Packet & Homer

ACME's *"packet-trace"* command can capture RFC 2003 *(IP to IP encapsulated)* SIP signaling on the Net-Net SBC and natively mirror it to your Homer SIP Capture server. 

To configure, we need to create a capture receiver:
```
capture-receiver
        state               enabled
        ip-address          192.168.0.1
        network-interface   m00:0
        last-modified-by    engineer@192.168.30.1
        last-modified-date  2011-10-10 00:00:01
```
or
```
packet-trace-config < state | address | network-interface | select| no | show | done | exit>
```

The *"packet-trace"* command on the Net-Net SBC can now duplicate all packets sent to and from the endpoint identified by the IP address on the specified Net-Net SBC network interface:
```
#packet-trace start Access:0 192.168.30.5 5060 5060
```

If you access and network side present different CALL-ID breaking call-flow correlation, use HMR to inject a X-CID: header containing the Call-ID from A-leg into INVITE in your B-leg.
