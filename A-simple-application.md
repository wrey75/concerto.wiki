Creating an application is quite easy. Just follow the steps.

We consider the root for your website is in `$WWW` (usually in `/var/html/www` when you install an Apache2 server with Ubuntu). Your public directory is then `$WWW/htdocs` and the directory for Composer is `$WWW/vendor`. We consider the directory `$WWW/lib` will be used to safely store the PHP files not exposed to the users.

## Create a minimal code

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

To do this, just try the following code (use `$WWW/htdocs/hello.php`):

```
<?php

include __DIR__ . '/../lib/init.php';
echo $app->header('Hello');
echo "<h1>Hello World</h1>\n"
echo $app->footer();
```

With this simple code, you will have a `<head>` part including a title and a link to Bootstrap (though its CDN). You also have a link to shim and Respond.js for IE8 compatibility. It's working.


## Enhancing you application.

You have to include your `init.php` for each page and call the header() and footer() methods. Of course, you can override them directly.
 
In the configuration the "app" entry is used for the application itself. `$CONFIG['app']['log']` will be used for the log information (if you want to use it).

`$CONFIG['app']['debug']` is used to know if your application runs in debug (if `true`) or production mode (if `false`). Basically, the debug mode provides cleaner HTML output. You can check the application mode through the `isDebug()` method.

### Getting configuration values.

The method getConfig() is used to retrieve a configuration value. Use the dotation notation. For exemple 'app.log' will retrieve `$CONFIG['app']['log']`.

You can get the IE version through the `IE_version()` method. Returns 100 if not Microsoft Internet Explorer or the version is above IE9. This is to check if the user uses a quite old technology or not.

### `<div>` helper

The `BasicApplication` delivers two methods to manage the div tag. One to open a div and one to close it.

`open_div( $class, $id, $attrs )` is used to open a `<div>`. Only the class is mandatory (and often related to Bootstrap CSS). The `id` can be provided and should be unique. If you need other attributes, give them through `$attrs` (an array with key/values).

`close_div()` will close the `<div>`. Note you can close several`<div>` at a time by providing the number of `<div>` to close as the parameter of the method. In DEBUG mode, a comment is added to match the opening `<div>`.

### Some tag helpers

You can use the `std::tag()` to generate tags. But, in an application, you can also use some high-level helpers provided by the `BasicApplication` class.

The `css()` method will return the HTML tag for a CSS. The parameter is the URL of the CSS itself. You can give more than one CSS file by giving a list of files in an array.

The `meta($name, $value)` method will return the HTML tag for a `<META name="$name" content="$value">`. The parameter is the URL of the CSS itself. You can give more than one CSS file by giving a list of files in an array.

The `script($url)` method will return the HTML tag for a script.

### The `header()` method

The `header()` will do the following stuff (except it has been overridden by your own implementation):

  # call the `pre_headers()` method (which, by default, set the Content-type to HTML with UTF-8 encoding, request a EDGE mode for Internet Explorer and activate the gzip compression when applicable). This method can be overridden.
  # Generate a basic `<head>` tag including the title.

### Log

You can log directly using the `debug()`, `info()`, `warn()`, `error()`, `fatal()`.

### Some spicy methods

For real french people, you have a delicious `frquotes()` method to display stuff (plain texte only) included in double brackets.  
 





