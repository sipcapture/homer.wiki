# Updating Homer 5.x to latest GIT
This guide provides a quick guide to update your __EXISTING__ Homer 5 setup to the latest version.

This guide is **NOT** intended for Homer 3.x to 5.x upgrades!

Assuming your web path being ```/var/www/sipcapture``` execute the following actions:

### Backup 
```
cp -r /var/www/sipcapture/htdocs /var/www/htdocs-backup
```

### Pull Latest & Update
```
cd /usr/src/homer
rm -rf homer-ui && rm -rf homer-api
git clone http://github.com/sipcapture/homer-ui && git clone http://github.com/sipcapture/homer-api
cd homer-ui
cp -r ./* /var/www/sipcapture/htdocs
cd ..
cd homer-api
cp -r ./api/* /var/www/sipcapture/htdocs/api
```

