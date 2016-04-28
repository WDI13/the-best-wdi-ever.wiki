## Explain the difference between empty? and nil?
In Ruby, `nil` is an object, so methods can be called on it.
ie. `nil.class` will be `NilClass`
`empty?` is a standard method for some objects like arrays, hashes, or strings. Its exact behaviour will depend on the specific object. Typically it returns true if the object contains no elements.

Eg 1. Strings
```
x = ''
x.empty? # true
x.nil? # false
```

Eg 2. Arrays
```
x = []
x.empty? # true
x.nil? # false
```

Eg 3. Hashes
```
x = {}
x.empty? # true
x.nil? # false
```


## What is a framework?
A framework
- is a universal, reusable software environment that provides particular functionality as part of a larger software platform to facilitate development of software applications
- is a software framework is a re-usable **design** for a software system (or subsystem).
- embodies some abstract design, with more behavior built in. In order to use it you need to insert your behavior into various places in the framework either by subclassing or by plugging in your own classes. The framework's code then calls your code at these points.
- Eg. Rails, Backbone, AngularJS, React

A library
- is essentially a set of functions that you can call, these days usually organized into classes (each call does some work and returns control to the client)
- is just that, "a library". It is a **collection of objects/functions/methods** (depending on your language) and your application "links" against it and thus can use the objects/functions/methods. It is basically a file containing re-usable code that can usually be shared among multiple applications (you don't have to write the same code over and over again).
- CSS libraries: Bootstrap
- DOM manipulation libraries: jQuery


Summary
- your code calls a library but a framework calls your code (this is called "Inversion of Control")

## How does MVC work?