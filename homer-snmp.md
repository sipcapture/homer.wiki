

### Monitoring HOMER via SNMP

The projects provides component [homer-snmp](https://github.com/sipcapture/homer-snmp) to bridge the SIPCAPTURE API and return queries via SNMP

### Usage

* Clone git repository ```https://github.com/sipcapture/homer-snmp```
* Install using ```npm```
* Configure API settings & Auth in ```config.js```
* Start the service using ```npm start```
* Test using ```snmpget -v 2c -c any localhost 1.3.6.1.4.1.37476.9000.25.1.0 ```
* Run forever ```npm run forever```

### OID 

Sipcapture uses its reserved OID Root **1.3.6.1.4.1.37476.9000.25**

| OID                            | Value           | Source  |
| ------------------------------ |:--------------- |:------- |
| 1.3.6.1.4.1.37476.9000.25      | OID ROOT        |         |
| 1.3.6.1.4.1.37476.9000.25.1.0  | Hostname        | OS      |
| 1.3.6.1.4.1.37476.9000.25.2.0  | Uptime          | OS      |
| 1.3.6.1.4.1.37476.9000.25.3.0  | Load Avg        | OS      |
| 1.3.6.1.4.1.37476.9000.25.4.0  | Free Memory     | OS      |
| 1.3.6.1.4.1.37476.9000.25.5.0  | Total Memory    | OS      |
|   |  |  |
|   |  |  |
| 1.3.6.1.4.1.37476.9000.25.10.0      | Stats  ROOT  | API   |
| 1.3.6.1.4.1.37476.9000.25.10.5.1.0  | Packet Count @5m   | API   |
| 1.3.6.1.4.1.37476.9000.25.10.5.2.0  | Packet Size @5m   | API   |
| 1.3.6.1.4.1.37476.9000.25.10.5.3.0  | ASR @5m   | API   |
| 1.3.6.1.4.1.37476.9000.25.10.5.4.0  | NER @5m   | API   |
| 1.3.6.1.4.1.37476.9000.25.10.15.1.0  | Packet Count @15m   | API   |
| 1.3.6.1.4.1.37476.9000.25.10.15.2.0  | Packet Size @15m   | API   |
| 1.3.6.1.4.1.37476.9000.25.10.15.3.0  | ASR @15m   | API   |
| 1.3.6.1.4.1.37476.9000.25.10.15.4.0  | NER @15m   | API   |
|   |  |  |
|   |  |  |
| 1.3.6.1.4.1.37476.9000.25.11.0      | Alarms  ROOT  | API   |
| 1.3.6.1.4.1.37476.9000.25.11.5.0      | Alarm Count @5m  | API   |
| 1.3.6.1.4.1.37476.9000.25.11.15.0      | Alarm Count @15m  | API   |
| 1.3.6.1.4.1.37476.9000.25.11.30.0      | Alarm Count @30m  | API   |
| 1.3.6.1.4.1.37476.9000.25.11.60.0      | Alarm Count @60m  | API   |
