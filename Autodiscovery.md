You can use the `EWSAutodiscover` class can be used to detect the correct URL for you exchange server and retrieve proper client settings. The easiest way to utilize autodiscovery would be the following:
```php
<?php
$ews = EWSAutodiscover::getEWS($email, $password);
```

If you need to specify the path to a valid Certificate Authority, you can use the following:
```php
<?php
$auto = new EWSAutodiscover($email, $password);
$auto->setCAInfo('/path/to/your/cacert.pem');
$ews = $auto->newEWS();
```

In both examples, `$ews` will either be `false` or an instance of `ExchangeWebServices`.

For more information in the Exchange Autodiscovery implementation, see the following resources:
* http://technet.microsoft.com/en-us/library/bb332063(EXCHG.80).aspx
* http://technet.microsoft.com/en-us/library/bb124251.aspx
* https://www.testexchangeconnectivity.com