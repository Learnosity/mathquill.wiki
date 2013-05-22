We're pretty OCD about our code. Since you'll have to put up with our idiosyncrasies to contribute to MathQuill, we figured we should write them down.

Git Commit Messages
================================

We try to follow [standard git commit message guidelines][1]:
- first line summarizes "what changed" and as much "why" as fits
    + 50 character soft limit, 72 character hard limit. Specifically, the last word can stick out past the 50-character-line (but not too far)
    + "hashtags", a homegrown convention, ignore the 50 character line (but not the 72 character one)
- if there's a body, a blank line after the first line is mandatory
- body obeys 72 character line length, except for stuff like URLs and pasted text like error messages that should be preserved verbatim
- be imperative: "Fix bug" and not "Fixed bug" or "Fixes bug"
- be specific and descriptive: "Fix spacing in Fragment.between", not "Cleanup"

[1]: http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html

JavaScript
================================

Format and code samples graciously borrowed (and by borrowed I mean plagiarized) from: http://docs.jquery.com/JQuery_Core_Style_Guidelines

### Semicolons
* Semicolons terminate all statements, including inside one-liner functions, except statement blocks.
```js
// Heresy:
f(function() { return blah() })
while (predicate()) {
  a = x.something()
  b += a
};

// Sacred:
f(function() { return blah(); });
while (predicate()) {
  a = x.something();
  b += a;
}
```

### Spacing
* Indent your code with soft tabs, 2 spaces. There should be no hard tab characters anywhere, ever.
* Strip all trailing whitespace, including on empty lines.
* Make sure your files end with newlines (looking at you, TextMate users)
* A single space always follows keywords, colons, and commas, and always separates oppositely-directed delimiters (like `) {`)
``` javascript
// Heresy:
if(blah==="foo"){
  foo("bar","baz",{zoo:1});
}

// Sacred:
if (blah === "foo") {
  foo("bar", "baz", { zoo: 1 });
}
```

* The exception to this is the `function` keyword, which is always followed directly by `(`
``` js
// Heresy:
function (foo) { bar(); }

// Sacred:
function(foo) { bar(); }
```

* No parentheses padding
``` javascript
// Heresy:
foo( "bar", "baz", { zoo: 1 } );

// Sacred:
foo("bar", "baz", { zoo: 1 });
```
* Opening braces are always prefixed by a space.
``` js
// Heresy:
{a: 1, b: function() {return 2;}}

// Sacred:
{ a: 1, b: function() { return 2 } }
```

### Equality
* Always use `===`. Seriously. If you use `==` we will flay you.

### Blocks
* Braces should always be used on `if/else/for/while/try`, unless they are a single line.  `if` statements with `else` blocks should always be multiple lines and have braces.
``` javascript
// Heresy:
if (cond)
  blah();

// Heresy:
if (cond) { blah(); }

// Heresy:
if (cond) blah();
else foo();

// Sacred:
if (cond) {
   blah();
}

// Sacred:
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
     f3();
   }
```
* No using `&&` as a conditional; i.e. `variable && variable.method()`.  Use `if (variable) variable.method()` instead.

### Strings
* Strings should always use double-quotes in HTML/CSS, and single-quotes in JavaScript.