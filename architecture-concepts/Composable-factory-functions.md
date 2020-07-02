[Home](https://github.com/gyraff/gyraff/wiki) »  Architecture concepts » Composable 
factory functions

A factory as explained before is a function that returns an object or another function. In comparision
to classes which are reusable (classes can be extended, methods of classes can be overwritten, etc.),
factories are not.

To overcome this limitation, `Gyraff` provides [@gyraff/factory](https://github.com/gyraff/gyraff/tree/master/packages/factory) package which enables you to
create composable factory functions (CFF). CFF are reusable factories which can be composed to
create new factories.

`Gyraff` promotes the use of CFF over classes for many reasons:

* First of all, CFF are more flexible. You can create and compose as many CFF functions as you want with
no limitations. By contrast, multiple inheritance is not support by classes: You cannot
extend a class from more than one class at the same time.

* Without TypeScript, JavaScript has limited support for true OPP using classes. Even with TypeScript OOP still 
limited. OOP using factories is a lot of fun!

* Factories are intuitive and more native to the JavaScript world than classes. Classes are just
syntactic sugar for the existing prototype based inheritance.

All the framework's components are implemented using CFF.

## CFF API

See [@gyraff/factory](https://github.com/gyraff/gyraff/tree/master/packages/factory) for more details.