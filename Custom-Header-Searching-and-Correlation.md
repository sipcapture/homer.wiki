This article describes the process and steps required to extract custom SIP `X-headers` for search and correlation purposes.

# 1. Add Custom Header in heplify-server 

`X-Headers` are extracted at the capture layer by `heplify-server` which in turn encodes the additional parameters in HEP header fields.

- *Correlation Only* Headers which do not require search should be _"normalized"_ to `correlation_id` headers using `AlegIDs`
- *Search + Correlation* Headers which require full indexing should be extracted using `CustomHeader` 

Edit `/etc/heplify-server.toml`

add custom header information 
```
AlegIDs               = ["XCallID"] # Custom Header(s) will be used as Correlation ID (first match)
ForceALegID           = true
CustomHeader          = ["X-CID","XCallID"] # Custom Headers will be Indexed for Header search
```
if you are running a docker container, add custom headers by setting an environment variable
```
"HEPLIFYSERVER_CUSTOMHEADER=X-CID,XCallID"
``` 
restart heplify-server
```
systemctl restart heplify-server.service
```

# 2. Add Mappings in homer-app

Go to `settings` in homer UI and click on `mappings`, Edit **profile** 'call' with **HEP ID** '1'. 

![](https://i.imgur.com/w8DvAXQ.jpg)

Add the following at end of `Field Mapping`

```
.
.
.
    },
    {
        "id": "data_header.X-CID",
        "name": "X-CID",
        "type": "string",
        "index": "none",
        "form_type": "input",
        "position": 25,
        "skip": false,
        "hide": true
    },
    {
        "id": "data_header.XCallID",
        "name": "XCallID",
        "type": "string",
        "index": "none",
        "form_type": "input",
        "position": 26,
        "skip": false,
        "hide": true
    }
]
```
Like this

![](https://i.imgur.com/9Xvtcts.jpg)

# 3. Call SIP Search Widget Settings

Go to `Home` screen of homer. Eidt settings of `Call SIP Search` widget. 

![](https://i.imgur.com/y1t6x4I.jpg)

Move X-CID and XCallID to active list. 

![](https://i.imgur.com/YcbD3on.jpg)

# 4. Search with Custom Header

now you will be able to search with custom Header field.

![](https://i.imgur.com/6Vy6jYX.jpg) 

Note: Custom Header search will work new calls only. 
