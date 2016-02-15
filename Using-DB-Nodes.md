# HOMER 5 DB NODES

## Introduction
HOMER is by default configured in ```SINGLE_NODE``` mode where the API refers to its own database for querying. For more complex setups, external database nodes can be configured and enabled for UI searches.

## Single Node (default)
Single node is enabled by default in [configuration.php](https://github.com/sipcapture/homer-api/blob/master/api/configuration_example.php#L15)

```
define('SINGLE_NODE', 1);
```


## Multi Node (optional)

To enable multi-node support, edit the following parameter in [configuration.php](https://github.com/sipcapture/homer-api/blob/master/api/configuration_example.php#L15)

```
define('SINGLE_NODE', 0);
```

Next, using the **Admin Panel** of your HOMER-UI add your mysql nodes into the database. Doublecheck your details and make sure your IPs and authentication credentials being correct.

![](http://i.imgur.com/WvQdba0.png)
_Doublecheck your details and authentication credentials being correct!_

You will be able to perform searches across different nodes via the dedicated selector:

![](http://i.imgur.com/HgRCUWR.png)

