Mathquill uses the [Pjs framework][pjs] for classical inheritance.  You can use the function `P` to create classes like so:

``` js
var MyClass = P(function(_) {
  _.myMethod = function() { ... };
});
```

For more info, see the [Pjs readme][pjs]

[pjs]: http://github.com/jayferd/pjs
