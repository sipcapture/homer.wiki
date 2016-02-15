Multipe nodes:

by default Homer 5 works as single node server.

in the configuration.php :

https://github.com/sipcapture/homer-api/blob/master/api/configuration_example.php#L15

change this param to 0
define('SINGLE_NODE', 0);

open Web UI and go to the Admin section:

please add your mysql nodes into Admin nodes. Be sure that your password is correct:


and now during search your can select multiple nodes for search.


