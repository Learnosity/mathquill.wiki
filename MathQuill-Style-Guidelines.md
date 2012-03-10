We're pretty OCD about our code. Since you'll have to put up with our idiosyncrasies to contribute to MathQuill, we figured we should write them down. Format and code samples graciously borrowed (and by borrowed I mean plagiarized) from: http://docs.jquery.com/JQuery_Core_Style_Guidelines

# Spacing
* Indent your code. Tabs = 2 spaces. No exceptions
* Use liberal spacing in your code.
``` javascript
// No:
if(blah==="foo"){
  foo("bar","baz",{zoo:1});
}

// Yes:
if (blah === "foo") {
  foo("bar", "baz", {zoo: 1});
}
```
* No parentheses padding
``` javascript
// No:
foo( "bar", "baz", {zoo: 1} );
// Yes:
foo("bar", "baz", {zoo: 1});
```
* Opening braces are always prefixed by a space.
* Don't use tabs at the beginning of a line.
* Lines with nothing on them should have no whitespace.
* No whitespace at the end of a line.

# Equality
* Always use `===`. Seriously. If you use `==` we will flay you.

# Blocks
* Braces should always be used on `if/else/for/while/try`, unless they are a single line.
``` javascript
// NO:
if ( true )
   blah();

// YES:
if ( true ) {
   blah();
}

// OKAY:
if (true) return;
```
* `else/else if/catch` go on the same line as the brace.
``` javascript
   if ( blah ) {
      baz();
   } else {
      baz2();
   }
```
* No using `&&` as a conditional; i.e. `variable && variable.method()`.

# Strings
* Strings should always use double-quotes in html/css, and single-quotes in javascript.