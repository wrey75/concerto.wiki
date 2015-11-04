This a quick introduction to the Concerto library.

# Philosophy
Rather than providing very high-level paradism for programming in PHP, Concerto is delivering a basic collection of classes and methods intended to work together and be easy to use.

Rather than creating a framework philosophy, Concerto provides many helpers. These helpers are intended to be used in many parts of you code.

## The UTF-8 paradism

All the stuff is intended to be used with UTF-8 encoding. It means that is you use the basic ISO-Latin-1 encoding, you should _not_ use the library methods (especially for string manipulation). It means you have to tell to MySQL to work with UTF-8 locally (you can use UTF-8 locally even your server use ISO-Latin-1 encoding but, in this case, I advice to change the server configuration if possible).  

## Documentation
You can have a description of all the methods directly with the autocompletion of the Eclipse PDT editor (but should also work with any smart PHP editor). This wiki is more a cookbook than a reference.  

## Deprecation
Because PHP is growing and evolves and because the library is maintained and used, we see sometimes weak conception. We try to fix as quickly as possible and sometimes, we deprecate some functions or methods. You should not care a lot about deprecation because we try to keep the library clean and compatible. But we encourage to move to the new provided methods as soon as possible. We generally provide the way to do in the documentation of the method (or the documentation of the class). 

## Dependencies
Even this is not mandatory, we rely on some out-of-the-box libraries to quickly develop your web site. If you do not wish to use our plug-in for the forms or the display of tables, you can ignore those dependencies.

* We rely on JQuery and Twitter Bootstrap for the HTML generation. The forms are all based on Bootstrap code.
* We also rely on Google Maps for the input of locations in forms.
* In addition, we rely on [Datatables](https://www.datatables.net/) plug-in for displaying tables (with smart implementation).

## My first application

If you want to create an application, you should inherit from the [BasicApplication](https://github.com/wrey75/concerto/blob/master/src/BasicApplication.php) class. This class included many stuff linked to a real application. See [this page](A-simple-application) to understand how to use this class and how to interoperate with the rest of the library.

# The `std` class.

The `\Concerto\std` class is intended for many stuff. This class is a big helper that only have static functions. You should never create an object (even if you can). The class contains many usual stuff. This is the backbone of the library: this class is intensively used in all other parts of the code.

NOTE: as it is a very used library, it is a good idea to use a "abreviated" from of the class. Just add `class std extends Concerto\std {}` to declare your OWN standard class in your code. You also can add some behaviors you need if necessary.

## String methods
NOTE: These methods are intended to be used on UTF-8 strings only. 

You can manipulate string quite easily and you have several useful methods:
* `html()` to convert text into a compatible HTML display. This method is a replacement for the original [htmlspecialchars()](http://php.net/manual/function.htmlspecialchars.php) method but accept an array of strings. In this case, the lines are separated with `<br>` (or another text you can provide).
* `lower()` and `upper()` to convert in lowercase or uppercase a string (in UTF-8). Use internally [mb_strtolower()](http://php.net/manual/function.mb_strtolower.php) and [mb_strtoupper()](http://php.net/manual/function.mb_strtoupper.php).
* `len()` calculates the length of an UTF-8 string (in characters, not bytes).
* `endsWith()` and `beginsWith()` is used to check if the end (or the beginning respectively) of the string matches with another string.
* `url_text()` is used to convert a text in a _URL compatible text_. It is mainly used to generate some page naming using no space and trying to convert special characters to ASCII.




 