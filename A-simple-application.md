Creating an application is quite easy. Just follow the steps.

We consider the root for your website is in `$WWW` (usually in `/var/html/www` when you install an Apache2 server with Ubuntu). Your public directory is then `$WWW/htdocs` and the directory for Composer is `$WWW/vendor`. We consider the directory `$WWW/lib` will be used to safely store the PHP files not exposed to the users.

## Create a `init.php` file

This file will contains all the stuff related to your application and will be included in ALL your pages.

Create a `$WWW/lib/init.php` containing the following:

```
<?php
    date_default_timezone_set('Europe/London'); // You should alway do it (to avoid warnings)
    ini_set("default_charset", "UTF-8"); // Good assumption but not mandatory 

    include __DIR__.'/../vendor/autoload.php';
    include __DIR__.'/config.php'; 
    include __DIR__.'/application.php';

    class std extends Concerto\std {}

    $app = new Application( $CONFIG );
```

Do not close the `php` tag: it is not necessary and avoid issues due to empty lines at the end of the PHP scripts.

In the file `$WWW/lib/config.php`, you define a `$CONFIG` variable containing the configuration.
In the file `$WWW/lib/application.php`, you define you application as a class inheriting of BasicApplication. See below.

Create a `$WWW/lib/application.php` containing the following:

```
<?php

/**
 * The base of the application. Contains the smart stuff.
 * 
 * @author wrey75@gmail.com
 *
 */
class Application extends \Concerto\BasicApplication {
}

```


Create a `$WWW/lib/config.php` containing the following:

```
<?php

$CONFIG = [
  // Insert configuration information 
];

```


That's all folks. Just create a page for testing. It should work.

To do this, just try the following code (use `$WWW/htdocs/hello.php'):

```
<?php

include __DIR__ . '/../lib/init.php';
echo $app->header('Hello');
echo "<h1>Hello World</h1>\n"
echo $app->footer();

```
