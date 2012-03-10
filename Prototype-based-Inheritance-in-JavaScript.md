A simple and clear introduction to prototypes in JavaScript, as used for object-oriented inheritance.

This assumes familiarity with JavaScript's `function` syntax (`function todo(){ alert('still ToDo'); }`) and object property access (`var scores = {pirates: 0, ninjas: 0}; scores.ninjas += 9000;`), including methods (`scores.reset = function(){ this.pirates = 0; ninjas = 0; }; scores.reset();`). If you need a guide to that, check out [Codecademy](http://codecademy.com).

Editorializing:
- Most object-oriented programming languages today are class-based: every object is an instance of a class, and classes inherit from classes. Prototype-based systems are simpler: objects inherit directly from objects. They are at least as powerful: a class hierarchy is still a common pattern, and you can just use an object to represent a class.

Here's how prototypes work in JavaScript:
- Every object has an internal property pointing to its prototype, called <code>&#91;&#91;Prototype&#93;&#93;</code> by the ECMAScript 3 spec. You cannot access or mutate the internal <code>&#91;&#91;Prototype&#93;&#93;</code> property.
    + (This is an oversimplification: I'm ignoring `Object.getPrototypeOf` and `.__proto__`, which are not universally supported.)
- You can set this property when an object is created, if you create it in a certain way:

    var aPrototypeObj = {};
    function Cons(){}
    Cons.prototype = aPrototypeObj;
    var obj = new Maker;

Now `obj`'s internal <code>&#91;&#91;Prototype&#93;&#93;</code> property points to `aPrototypeObj`. You have to trust me, because you can't access it and check.
- So, why do we care? Here's why it's called prototype-based _inheritance_: when you access a property of an object, and that property can't be found, the object's prototype is checked:

    aPrototypeObj.whoWantsIceCream = 'me!';
    alert(obj.whoWantsIceCream); //will alert 'me!'

This works with methods, too, since calling a method is just calling the function value of an ordinary property access:

    aPrototypeObj.kickAndScream = function() { alert('NOOOO!'); };
    obj.kickAndScream(); //will alert 'NOOOO!'

- This works recursively: when you access a property of an object, and that property can't be found, the object's prototype is checked, and if the property can't be found on the prototype either, well, the prototype is an object too, and has a prototype, too, so the prototype's prototype is checked, too, and so on, up the chain of prototypes.

    function Cons2(){}
    Cons2.prototype = obj;
    var obj2 = new Cons2;
    obj2.kickAndScream(); //will alert 'NOOOO!'

- **Warning:** Don't confuse `.prototype` for the internal <code>&#91;&#91;Prototype&#93;&#93;</code> of `Cons` or `Cons2`. All `.prototype` is, is when you create an object by doing `new Cons`, the internal <code>&#91;&#91;Prototype&#93;&#93;</code> property is set to the object that `Cons.prototype` points to. Ditto for `Cons2` and any other function you call with `new`.
- Such functions you call with `new` are called "constructors" in JavaScript parlance.
- Like all functions, constructors like `Cons` and `Cons2`'s internal <code>&#91;&#91;Prototype&#93;&#93;</code> property points to the object `Function.prototype` points to.
- The internal <code>&#91;&#91;Prototype&#93;&#93;</code> property of objects created with the object literal, like `{}`, points the object `Object.prototype` points to.
- All functions are constructors, actually. When created, an object is created and assigned to the `.prototype` property:

    function Maker(){}
    var madeObj = new Maker;
    Maker.prototype.lol = function() { alert('lol!'); };
    madeObj.lol(); //will alert 'lol!'

- **Warning:** The initial `.prototype` property of constructors has a `.constructor` property, but it's not special, and in particular, it can get inherited misleadingly:

    alert(madeObj.constructor === Maker); //will alert 'true'
    function ChildMaker(){}
    ChildMaker = new Maker;
    var childObj = new ChildMaker;
    alert(childObj.constructor === Maker); //will alert 'true'