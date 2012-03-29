We're pretty OCD about our code. Since you'll have to put up with our idiosyncrasies to contribute to MathQuill, we figured we should write them down. Format and code samples graciously borrowed (and by borrowed I mean plagiarized) from: http://docs.jquery.com/JQuery_Core_Style_Guidelines

# Spacing
* Indent your code. Tabs = 2 spaces. No exceptions
* A space always follows keywords and commas, and always separates oppositely-directed delimiters (like `) {`)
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
if (cond)
   blah();

// YES:
if (cond) {
   blah();
}

// OKAY:
if (cond) return;
if (cond) blah();
```
* `else/else if/catch` go on the line after the close brace.
``` javascript
   if (cond1) {
     f1();
   }
   else if (cond2) {
     f2();
   }
   else {
     baz2();
   }
```
* No using `&&` as a conditional; i.e. `variable && variable.method()`.  Use `if (variable) variable.method()` instead.

# Strings
* Strings should always use double-quotes in html/css, and single-quotes in javascript.