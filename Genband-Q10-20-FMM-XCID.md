# GENBAND Q10/Q10 SBC FMM X-CID

### WARNING: THIS CODE IS NOT OFFICIAL OR EXTENSIVELY TESTED! 
## USE AT YOUR OWN RISK!

This fictional FMM rule example *SHOULD* copy the A-Leg Call-ID into an X-CID Header, leaked to to B-Leg for call correlation purposes:

##### On Ingress:

The trigger defined by the first two commands locates the Call-ID header in an INVITE request.
```
cli fmm trigger add xcid-hdr-t sip-header
cli fmm trigger edit xcid-hdr-t method is("INVITE") msg.type is("request") header.name is("Call-ID")
```
The next two commands save the value of the SIP header matched by the “xcid-hdr-t” trigger,
which is specified using the context element “xcid-hdr-t.header.value”, in a message scope variable called “message.saved-xcid-hdr’.
```
cli fmm action add save-xcid-hdr-a save
 cli fmm action edit save-xcid-hdr-a message.saved-from-hdr xcid-hdr-t.header.value
```

The following two commands create an action to insert the XCID header using the ingress Call-ID as value, 
saved using the previously populated variable var.message.saved-xcid-hdr
 
```
cli fmm action add insert-xcid-hdr-a insert
cli fmm action edit insert-xcid-hdr-a header.name "X-CID" var.message.saved-xcid-hdr 

```


--------------

### Full Script:
```
cli fmm trigger add xcid-hdr-t sip-header
cli fmm trigger edit xcid-hdr-t method is("INVITE") msg.type is("request") header.name is("Call-ID")

cli fmm action add save-xcid-hdr-a save
cli fmm action edit save-xcid-hdr-a message.saved-from-hdr xcid-hdr-t.header.value

cli fmm action add insert-xcid-hdr-a insert
cli fmm action edit insert-xcid-hdr-a header.name "X-CID" value var.message.saved-xcid-hdr
```