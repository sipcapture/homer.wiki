<img src="https://user-images.githubusercontent.com/1423657/55069501-8348c400-5084-11e9-9931-fefe0f9874a7.png" width=150 />

# Testing with hepgen.js

Not sure if your HOMER setup is operational? No problem!

[hepgen.js](https://github.com/sipcapture/hepgen.js) simulates a HEP capture agent and allows you to quick validate your system. Think of it as a SIPP for HEP packets you can use to simulate various scenarios and features.

### Requirements
* [NodeJS 14.x](https://nodejs.org/en/download/package-manager)

### Installation
Install `hepgen.js` globally using npm
```
npm install -g hepgen.js
```

### Testing
Let's run `hepgen.js` against oue HOMER deployment!

Replace `HOMER_IP` _(127.0.0.1)_ and `HOMER_PORT` _(9060)_ to point at your setup. You want to simulate an agent!

```
hepgen.js -s HOMER_IP -p HOMER_PORT -c $(npm root -g)/hepgen.js/config/b2bcall_rtcp.js
```

### Validation
Login to your HOMER instance, set the time range to the last 10 minutes, and search. Your HEPgen.js call should appear.

<img src="https://camo.githubusercontent.com/466c49d7ac60971f57eb553a104066a067058bb5c69bc6ebd45c8358a30b35f4/687474703a2f2f692e696d6775722e636f6d2f5a3378596244682e706e67" />