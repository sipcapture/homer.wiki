webHomer: Git DEV
Make sure you're using the webHomer 3.6 Dev Branch:

 git clone https://code.google.com/p/homer/
 cd homer
 cp -r webhomer /path/to/www/webhomer
Kamailio: Git DEV
In order to run Homer 3.6+ some features of Kamailio (currently 4.2) are required. Following is an example from mailing-list:

 git clone --depth 1 git://git.sip-router.org/sip-router kamailio
 cd kamailio/
 git checkout -b 4.2
 make include_modules="pv db_mysql sipcapture textops rtimer xlog sqlops htable sl siputils" cfg
 make all
 make install
 cp modules/sipcapture/example/kamailio.cfg /usr/local/etc/kamailio/kamailio.cfg
 kamctl start
Apache: mod_rewrite
webHomer 3.6+ uses the new api (REST), in order for this to work you MUST activate mod_rewrite (if the rewrite_module is not enabled in httpd.conf API 3.6 will not work)

i.e. Debian/Ubuntu:

sudo a2enmod rewrite
and in your apache's config, Document should have

AllowOverride all
http://httpd.apache.org/docs/2.2/mod/core.html#allowoverride

Apache's aliases use might prevent mod_rewrite from adding new paths.

In such case, you should edit 'api/.htaccess' file and change Rewrite rule:

RewriteRule ^(.*)$ /your_api_path/index.php [L]
Apache: Virtual Host
The following apache2 configuration snippet provides for webHomer needs in a vhost forcing https.

Example: /etc/apache2/sites-enabled/homer.yourdomain.org

<VirtualHost *:80>
        ServerAdmin admin@yourdomain.org
        ServerName  homer.yourdomain.org

        Redirect permanent / https://homer.yourdomain.org/
        # Logfiles
        ErrorLog  /var/vhosts/homer.yourdomain.org/logs/error.log
        CustomLog /var/vhosts/homer.yourdomain.org/logs/access.log combined
</VirtualHost>

<VirtualHost *:443>
        ServerAdmin admin@yourdomain.org
        ServerName  homer.yourdomain.org

        # Indexes + Directory Root.
        DirectoryIndex index.php index.html index.htm
        DocumentRoot /var/vhosts/homer.yourdomain.org/htdocs/

        <Directory />
                Options FollowSymLinks
                AllowOverride None
        </Directory>
        <Directory /var/vhosts/homer.yourdomain.org/htdocs/>
                Options Indexes FollowSymLinks MultiViews
                AllowOverride all
                Order allow,deny
                allow from all
        </Directory>

        # CGI Directory
        ScriptAlias /cgi-bin/ /var/vhosts/homer.yourdomain.org/cgi-bin/
        <Location "/var/vhosts/homer.yourdomain.org/cgi-bin">
                Options +ExecCGI -MultiViews
                Order allow,deny
                Allow from all
        </Location>

        <IfModule mod_ssl.c>
                SSLEngine on
                SSLCertificateFile /etc/apache2/apache.pem
        </IfModule>

        # Logfiles
        ErrorLog  /var/vhosts/homer.yourdomain.org/logs/error_ssl.log
        CustomLog /var/vhosts/homer.yourdomain.org/logs/access_ssl.log combined
</VirtualHost>
webHomer: url configuration
In order for webHomer 3.6+ to work with the new API, please always make sure your virtualhost mapping is correctly reflected in your webHomer configuration.php (ie when using: /webhomer/api VS. /api )

If you are mapping your virtualhost root for HOMER inside the /webhomer folder (ie: http://webhomer.yourdomain.org) as in the vhost example above, please refer to the following snippet:

define('PCAPDIR',"/var/vhosts/homer.yourdomain.org/htdocs/tmp/");
define('WEBPCAPLOC',"/tmp/");
define('APIURL',"http://localhost");
define('APILOC',"/api/");
On the other hand, if webHomer is a folder and the URL for your setup happens to be http://domain.com/webhomer/ the following will apply:

define('PCAPDIR',"/var/www/webhomer/tmp/");
define('WEBPCAPLOC',"/webhomer/tmp/");
define('APIURL',"http://localhost");
define('APILOC',"/webhomer/api/");
and so on...

PHP Settings
To avoid 'Timeout error' on searches try disable warnings log in STDOUTPUT in php.ini by using error_reporting() or using the following command:

 php_flag display_errors off
MySQL Tables
since H3.5 we switched from MyISAM to InnoDB with barracuda support.

#$engine = "MyISAM";
$engine = "InnoDB";
and for barracuda:

$compress = "ROW_FORMAT=COMPRESSED KEY_BLOCK_SIZE=8";
Model your my.cnf based on the following example:

#Caches
tmp_table_size                 = 32M
max_heap_table_size            = 4G
query_cache_type               = 0
query_cache_size               = 0
max_connections                = 500
thread_cache_size              = 50
open_files_limit               = 65535
table_definition_cache         = 1024   
table_open_cache               = 2048

#INNODB
innodb_flush_method            = O_DIRECT
innodb_log_files_in_group      = 2
innodb_log_file_size           = 500M
innodb_flush_log_at_trx_commit = 2
innodb_file_per_table          = 1
innodb_buffer_pool_size        = 4G
innodb_stats_on_metadata       = 0
innodb_file_format             = barracuda
Note: the above example is suitable for servers with min. 8 GB RAM

SQL Schema
You can find the new SQL schema here (#4):

https://code.google.com/p/homer/source/browse/sql/create_sipcapture_version_4.sql

You can also use partrotate_unixtimestamp.pl with shell script to rotate multiple tables:

https://code.google.com/p/homer/source/browse/scripts/partrotate_unixtimestamp.pl

and

https://code.google.com/p/homer/source/browse/scripts/rotate.sh

Statistic Tables
webHomer 3.6+ now use new statistics tables and performs all calculations within Kamailio, and no longer requires/uses external script statistic.pl You can import the following structure to your existing homer database (by default: homer_db), for example:

mysql -u "$sqluser" -p"$sqlpassword" homer_db < webhomer/sql/statistics.sql
new statistic table:
https://code.google.com/p/homer/source/browse/sql/statistics.sql
new kamailio.cfg:
https://code.google.com/p/homer/source/browse/configs/kamailio.cfg

please use the above config as example to get started