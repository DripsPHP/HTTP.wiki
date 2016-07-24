Der Response dient zum Senden einer Antwort an den jeweiligen Webseitenbesucher.

## Beispiel

```php
<?php

use Drips\HTTP\Response;

$response = new Response;
$response->status = 200; // Status: OK ... optional: 200 wird standardmäßig verwendet!
$response->body = '<h1>It works!</h1>';
$response->send();
```

> HTTP-Header können mithilfe von `$response->setHeader($name, $value)` gesetzt werden. z.B.: `$response->setHeader('Content-Type', 'text/html');`