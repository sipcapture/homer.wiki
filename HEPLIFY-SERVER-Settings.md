##### HEP Socket for UDP Traffic
```
HEPAddr               = "0.0.0.0:9060"
```

##### HEP Socket for TCP Traffic
```
HEPTCPAddr            = ""
```

##### HEP Socket for TLS Traffic
```
HEPTLSAddr            = "0.0.0.0:9060"
```

##### Elasticsearch Endpoint Address
```
ESAddr                = ""
```
##### Elasticsearch Endpoint discovery
```
ESDiscovery           = true
```

##### Loki Endpoint Address
```
LokiURL               = ""
```
##### Loki Bulk Max Size
```
LokiBulk              = 200
```
##### Loki Bulk Timeout
```
LokiTimer             = 4
```
##### Loki Buffer size
```
LokiBuffer            = 100000
```
##### TBD
```
LokiHEPFilter         = []
```
##### Prometheus Endpoint Address
```
PromAddr              = ""
```
##### Prometheus Target IP
```
PromTargetIP          = ""
```
##### Prometheus Target Name
```
PromTargetName        = ""
```
##### Database Schema (homer7, homer5)
```
DBShema               = "homer7"
```
##### Database Driver (postgres)
```
DBDriver              = "postgres"
```
##### Database Address
```
DBAddr                = "localhost:5432"
```
##### Database Auth User
```
DBUser                = "postgres"
```
##### Database Auth Password
```
DBPass                = ""
```
##### Database Data Table name
```
DBDataTable           = "homer_data"
```
##### Database Config Table name
```
DBConfTable           = "homer_config"
```
##### Database Bulk max size
```
DBBulk                = 200
```
##### Database Bulk Timeout
```
DBTimer               = 4
```
##### Database Buffer Size
```
DBBuffer              = 400000
```
##### Database Worker Instances
```
DBWorker              = 8
```
##### Rotation Enable
```
DBRotate              = true
```
##### Database Rotation Settings
```
DBPartLog             = "2h"
DBPartSip             = "1h"
DBPartQos             = "6h"
```
##### Database Drop Settings
```
DBDropDays            = 14
DBDropDaysCall        = 0
DBDropDaysRegister    = 0
DBDropDaysDefault     = 0
DBDropOnStart         = false
```
##### Enable Packet De-Duplication
```
Dedup                 = false
```
##### Discard Methods (array)
```
DiscardMethod         = []
```
##### Custom Headers
```
AlegIDs               = []
CustomHeader          = []
```
##### Logger Settings
```
LogDbg                = ""
LogLvl                = "info"
LogStd                = false
LogSys                = false
```
##### Configuration Location
```
Config                = "./heplify-server.toml"
```
##### Configuration Web Editor URL
```
ConfigHTTPAddr        = ""
```
