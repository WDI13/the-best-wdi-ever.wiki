## Explain the difference between empty? and nil?
In Ruby, `nil` is an object, so methods can be called on it.
ie. `nil.class` will be `NilClass`
`empty?` is a standard method for some objects like arrays, hashes, or strings. Its exact behaviour will depend on the specific object. Typically it returns true if the object contains no elements.

```
x = ''
x.empty? # true
x.nil? # false
```

Eg 2.
```
x = []
x.empty? # true
x.nil? # false
```

Eg 3.
```
x = {}
x.empty? # true
x.nil? # false
```


## What is a framework?



## How does MVC work?