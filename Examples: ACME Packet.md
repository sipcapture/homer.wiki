## ORACLE/ACME Packet & Homer

ORACLE / ACME ACLI provides a *"packet-trace"* command which can capture [RFC2003](https://tools.ietf.org/html/rfc2003) *(IP Encapsulation within IP)* SIP signaling on the Net-Net SBC and natively mirror it to your Homer SIP Capture server. 

To configure, we need to create a capture receiver:
```
capture-receiver
        state               enabled
        ip-address          192.168.0.1
        network-interface   m00:0
        last-modified-by    engineer@192.168.30.1
        last-modified-date  2011-10-10 00:00:01
```

or alternatively:

```
packet-trace-config < state | address | network-interface | select| no | show | done | exit>
```

The *"packet-trace"* command on the Net-Net SBC can now duplicate all packets sent to and from the endpoint identified by the IP address on the specified Net-Net SBC network interface:
```
#packet-trace start Access:0 192.168.30.5 5060 5060
```

If you access and network side present different *Call-ID* header breaking call-flow correlation, you can use an *HMR* to inject a X-CID: header containing the Call-ID from A-leg into INVITE in your B-leg;

##### *Fictional HMR Example:*

```
sip-manipulation
        name                           xCID
        description                    Create_XCID
        split-headers
        join-headers
        header-rule
                name                           XCIDstore
                header-name                    Call-ID
                action                         store
                comparison-type                pattern-rule
                msg-type                       out-of-dialog
                methods                        INVITE
                match-value                    .*
                new-value
        header-rule
                name                   	       DeleteXCID
                header-name            	       X-CID
                action                 	       delete
                comparison-type        	       pattern-rule
                msg-type               	       request
                methods                	       INVITE
                match-value            	       .*
                new-value
        header-rule
                name                           addXCID
                header-name                    X-CID
                action                         add
                comparison-type                boolean
                msg-type                       out-of-dialog
                methods                        INVITE
                match-value                    !$XCIDstore
                new-value                      $XCIDstore.$0
```