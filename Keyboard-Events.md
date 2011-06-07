_The quick-and-dirty: event bubbling is faked in the math DOM, `keypress` remembers the last `keydown` event and does `setTimeout` to check textarea contents_

### Keyboard event handling control flow and API

Getting keyboard events to work for normal and special keys, for both a tap and holding down, is stupidly hard. According to [this excellent resource](http://unixpapa.com/js/key.html), the main hurdles that affect this project are as follows:
* In most browsers,
    * it's only possible to reliably tell special keys (like arrow keys, backspace, tab etc) apart from text entry with the `keydown` event object
        * e.g. on `keypress` the keycodes for the left, up, right and down arrow keys are identical to that of `%`, `&`, `'` and `(`, respectively
    * but it's only possible to reliably tell what character was typed by waiting and seeing what text was entered into the textarea
* Unfortunately,
    * some browsers, for special keys, only trigger `keydown`
    * some browsers, when you hold down a key, only repeatedly trigger `keypress`
* Furthermore, some browsers will only prevent default if `onkeypress` returns false and ignore what `onkeydown` returns

We provide an abstraction that is cross-browser but doesn't use browser-sniffing to hide these inconsistencies from "higher-level" handlers that actually deal with text entry and backspaces and stuff:
* The actual event handlers bound to the jQuery object (and hence, the HTML DOM Element) of the root math element share a closured `lastKeydn` object. 
    * `onkeydown`, the event object is stored at `lastKeydn.evt`, and the `lastKeydn.happened` flag is set to `true`.
        * Then the `keydown()` event handler on the cursor's parent MathElement is triggered, and the return value stored at `lastKeydn.returnValue`
    * `onkeypress`, we want to check if `keydown` was triggered since the last `keypress`
        * so check the `lastKeydn.happened` flag
            * if so, no longer true so set to `false`
            * else, trigger the `keydown()` event handler of the cursor's parent with `lastKeydn.evt` and store return value at `lastKeydn.returnValue`
        * now check `lastKeydn.returnValue`
            * if false, ignore the `keypress` event and return false
            * if true, `setTimeout(textInput)` to wait after the `keypress` event has been handled by the browser to see if text has been entered into the textarea, and if so trigger `textInput()` on the cursor's parent
* The `keydown()` and `textInput()` event handlers inherited by all MathElements from `MathElement.prototype` just "tail call":http://en.wikipedia.org/wiki/Tail_call the parent's keydown/keypress handler
    * The root math block overrides it's keydown and keypress event handlers to call the cursor's various write and backspace etc methods
    * Since the event bubbles up starting from the cursor's parent, MathElements like LatexCommandInput can override their keydown and keypress event handlers to do stuff when the cursor is in them and the user types something
        * Such MathElement key event handlers that don't want to cancel the bubbling of the event are required to explicitly fake the bubbling by calling the key event handlers of their parent MathElement
            * They can cancel the bubbling of the event by simply not calling their parent's event handlers
        * the `keydown()` event handler is also     *_required_    * to return either `false` or `true` depending on whether it wishes to prevent default or not, respectively
            * it may not return any other value, like `undefined`, as would be returned if it don't specify a return value
            * (here, the "default" actions being prevented include bubbling of the event in the HTML DOM--this is supposed to be it's own little self-contained Math DOM that dosn't know about the surrounding HTML, so whenever it wants to prevent the browser from dealing with an event, it also won't want the rest of the page to deal with it)

Tested (and confirmed working) on Mac for Safari 4, Opera 10.5, Chrome 5, Camino 2, Firefox 3.6, even OmniWeb 5.

Tested (and confirmed working) on Windows for IE8.
