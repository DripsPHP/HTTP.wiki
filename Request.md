Der eingehende Request wird als Objekt erfasst und beinhaltet somit alle erforderlichen Informationen, sowie Methoden um diese Auslesen zu können.

Innerhalb eines `Request`-Objekts befinden sich weitere Objekte (`DataCollection`):

 - `Get` - beinhaltet sämtliche $_GET-Informationen.
 - `Post` - beinhaltet sämtliche $_POST-Informationen.
 - `Session` - beinhaltet sämtliche $_SESSION-Informationen.
 - `Server` - beinhaltet sämtliche $_SERVER-Informationen.
 - `Cookie` - beinhaltet sämtliche $_COOKIE-Informationen.

Alle diese Informationen müssen zwingend über das Request-Objekt mithilfe der `DataCollection`-Schnittstellen (siehe [DataCollection](https://github.com/Prowect/DataStructures)) bearbeitet und ausgelesen werden, weil $_GET, $_POST, usw. geleert werden, um redundante Daten zu vermeiden.

Auf die einzelnen `DataCollections` kann wie folgt zugegriffen werden:

```php
<?php

use Drips\HTTP\Request;

$request = Request::getInstance();

$get = $request->get;
$post = $request->post;
$session = $request->session;
$server = $request->server;
$cookie = $request->cookie;
```

## Formulare

Die Formulardaten (unabhängig von GET/POST) können wie folgt abgerufen werden:

```php
<?php

use Drips\HTTP\Request;

$request = Request::getInstance();

$data = $request->getData(); // beinhaltet je nach Request-Methode die jeweilige DataCollection (Get, Post, ...)
```

> Die Formulardaten können geflasht werden, sodass sie auch auf der nächsten Seite zur Verfügung stehen: `$request->flashData()`.

## Session

Zusätzlich zur bestehenden Session-Funktionalität gibt es auch die Möglichkeit Daten zu Flashen. Hierbei wird der Wert der Session genau für einen weiteren Request gespeichert und anschließend wieder gelöscht.

```php
<?php

use Drips\HTTP\Request;

$request = Request::getInstance();

if($request->session->has('flashTest')){
   echo $request->session->get('flashTest');
} else {
   $request->session->flash('flashTest', 'Das ist ein Test!');
   // Seitenreload ...
}
```

> **Anmerkung:** beim `flash()` wird der Wert ausschließlich bis zum nächsten Seitenaufruf gespeichert. Somit ist er zunächst sichtbar, verschwindet allerdings beim Seitenreload.

Diese Funktion kann für die Ausgabe von Fehler- und Erfolgsmeldungen auf unterschiedlichen Seiten verwendet werden. 

## Cookie

Durch Verwendung des `Cookie`-Objekts ist die Verwendung der `setcookie()`-Funktion nicht mehr erforderlich, weil diesen Schritt bereits das Objekt beim Setzen eines Cookies durchführt.