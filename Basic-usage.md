Instantiate the client. Username and password are optional. They're only needed if you enabled Basic Auth in the Domoticz settings.

```
<?php
use rutgerkirkels\DomoticzPHP\Client;

$client = new Client('<domoticz_api_host>',<username>, <password>);
?>
```