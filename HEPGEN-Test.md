# Testing with Hepgen.js

Not sure if your HOMER setup is operational? No problem.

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


