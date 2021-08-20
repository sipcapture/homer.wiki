Sometimes we need custom headers for custom requirements. and we need to correlate calls with customer header. In this wiki we will add customer headers in homer UI. 

# 1. Add Custom Header in heplify-server 

Edit `/etc/heplify-server.toml`

add custom header information 
```
AlegIDs               = ["XCallID"] # For Correlation
ForceALegID           = true
CustomHeader          = ["X-CID","XCallID"] # Custom Header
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

Go to `settings` in homer UI and click on `mappings`, Edit **profile** 'call' with **HEP ID** '1'. Add the following at end of `Field Mapping`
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
        "hide": true,
        "sid_type": true
    },
    {
        "id": "data_header.XCallID",
        "name": "XCallID",
        "type": "string",
        "index": "none",
        "form_type": "input",
        "position": 26,
        "skip": false,
        "hide": true,
        "sid_type": true
    }
]
```

# 3. Call SIP Search Widget Settings

Go to `Home` screen of homer. Eidt settings of `Call SIP Search` widget. Move X-CID and XCallID to active list. 

