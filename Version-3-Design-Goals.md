# Design Goals for Version 3

Although this list does have some "Features" its really some lower level design goals to keep the code clean and easier to maintain.

* Code initially will only support Oracle version 11 and 12
* Developer Tracing (if needed) will be done with a compiler define. (Need to decide the name)
* No DBMS_Output calls without tester requesting them.
* No Side effects.  Tests should not alter the behavior of the test.
* Friendly to databases with tight security permissions.
* Plug in architecture used to all for add-ins and different reporting mechanisms
* Self Tests developed for the majority of the product.
* Easy Upgrade Path from Version 2

