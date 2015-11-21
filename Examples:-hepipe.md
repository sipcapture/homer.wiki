![Logo](https://camo.githubusercontent.com/2561c19bcf2d630dbe9dbcb5ca2c13debde71915/687474703a2f2f692e696d6775722e636f6d2f4c33595a5a2e706e67)

HEPipe (pronounced HEP-pipe) is a command-line application for logging arbitrary data (ie: logs, cdrs, debug lines) to a HEP/EEP capture server such as HOMER or PCAPTURE

### Usage
```
#### HEPipe HEADER PARAMS: 
timesec;timeusec;correlationid;source_ip;source_port;destination_ip;destinaton_port;payload in json OR string
```


### ![](http://i.imm.io/sEcH.png) HEPIPE Sample Configuration for HOMER5


```
## STRING Version
echo "${ts};${tsu};${callid};${localip};${syslogport};${localip};${syslogport};${message}" | hepipe -s 127.0.0.1 -p 7060 -i 2001 -t 100 -P HEP123

```
```
## JSON Version
echo "${ts};${tsu};${callid};${localip};${syslogport};${localip};${syslogport};{\"msg\": \"${message}\"}" | hepipe -s 127.0.0.1 -p 7060 -i 2001 -t 100 -P HEP123
```
