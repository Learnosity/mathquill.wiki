There's 3 groups of pieces: the **core**, the **controllers**, and the **commands**.
- The **controllers** listen for browser events or expose the public API, and call methods on `Cursor` representing high-level edit actions like `moveLeft` or `backspace`.
- The **core** exposes `Cursor` to the controllers, whose methods (representing high-level edit actions) call the appropriate methods on nodes in the edit tree, whose interfaces are defined by the core. The core also exposes a global registry of character and LaTeX commands that the controllers may insert at the cursor's position, or in place of the current selection.
- The **commands** are subclasses of `Node` like `Fraction` that implement the edit tree node interfaces and register themselves with the registry.

### Dependency Graph
![Dependency Graph](http://zwibbler.com/shared/3586.png)

### Core
- `tree.js`: no deps
    + base classes of the edit tree: only doing tree manipulation with these `adopt`/`disown` methods guarantees well-formedness of the tree
    + almost exactly [what it is as of <tt>0218612</tt>](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/tree.js)
- `cursor.js`: depends on `tree.js`
    + `Cursor` and `Selection` subclasses of `Point` and `Fragment`, respectively, representing the current cursor or selection position in each edit tree
        * sort of singletons, since there should only be one per edit tree and no two instances should ever interact, but technically not singletons since there may be any number of instances per JS environment
    + `Cursor` exposes methods representing high-level edit actions on the edit tree, implemented in terms of delegating to the appropriate method on the appropriate surrounding `Node`
    + pretty much [what it is as of <tt>0218612</tt>](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/cursor.js)
- `commands.js`: no deps
    + NOT what is in `commands.js` as of [<tt>0218612</tt>](https://github.com/mathquill/mathquill/commit/0218612e4126bca791f1c396fae2277778576790), except maybe the first line of code, [<tt>0218612</tt>/src/commands.js#L5](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/commands.js#L5)
    + will have a global registry of character and LaTeX commands for dependency inversion, so that commands can be defined independently of feature modules like LaTeX parsing that use them; may be as simple as just `var CharCmds = {}, LatexCmds = {};`

### Commands
- `math.js`: depends on `cursor.js`, `commands.js`
    + abstract base classes of math nodes `MathCommand` and `MathBlock`, and a concrete root node class `RootMathBlock`
    + like [what it is as of <tt>0218612</tt>](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/math.js), plus a `RootMathBlock`, like [from <tt>rootelements.js</tt>](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/rootelements.js#L196) but without `onKey`
- `math/*.js`: depends on `math.js`
    + concrete subclasses of `Node` implementing behavior specific to each math command
    + pretty much [what <tt>commands.js</tt> is as of <tt>0218612</tt>](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/commands.js), but split across multiple files, grouped logically
- `text.js`: depends on `cursor.js`, `commands.js`
    + concrete subclasses of `Node` implementing the behavior of a text block, plus a root node class `RootTextBlock`
    + like [what it is as of <tt>0218612</tt>](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/text.js), plus a `RootTextBlock`, like [from <tt>rootelements.js</tt>](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/rootelements.js#L391-L453) but not a fugly hack

### Controllers
- `api.js`: depends on `cursor.js`, `commands.js`, `latex.js`
    + exposed public API, including creating math and text fields, and static math
        * API includes parsing LaTeX into math and writing it with cursor
        * writing depends on the commands registry having been populated by the commands (blue arrows)
    + like [what <tt>publicapi.js</tt> is in #104](https://github.com/mathquill/mathquill/blob/2f4f7d6de52b5ae63e7cf5dcb34740ac4e5e5db8/src/publicapi.js), but, y'know, without the ridiculous `setMathQuillDot` and `createRoot`
- `events.js`: depends on `cursor.js`, `commands.js`, `latex.js`, `textarea.js`
    + the actual typing interaction, by dealing with the actual browser events
        * writing depends on the commands registry having been populated by the commands (blue arrows)
        * including pasting, which requires parsing pasted LaTeX
        * all the textarea event handlers are browser-independent, cross-browser differences are isolated to `textarea.js`
    + hopefully will have most of the event stuff [from <tt>createRoot</tt>](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/rootelements.js#L5-L194), plus like [all of <tt>RootMathBlock::onKey</tt>](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/rootelements.js#L213-L348), from [<tt>0218612</tt>](https://github.com/mathquill/mathquill/commit/0218612e4126bca791f1c396fae2277778576790)

##### Controller Utils
- `textarea.js`: no deps
    + an abstraction layer wrapping the textarea in an object with methods to manipulate and listen to events on, that hides all the nasty cross-browser incompatibilities behind a uniform API
        * Design goal: This is a *HARD* internal abstraction barrier. Cross-browser inconsistencies are not allowed to leak through and be dealt with by event handlers. All future cross-browser issues that arise must be dealt with here, and if necessary, the API updated.
    + exactly [what it is as of <tt>0218612</tt>](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/textarea.js)
- `latex.js`: depends on `parser.js`
    + just a LaTeX math parser, not all the LaTeX-related code, needs a better name
    + pretty much [what it is as of <tt>0218612</tt>](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/latex.js), but maybe with a text mode parser too, like [from <tt>RootTextBlock::renderLatex</tt>](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/rootelements.js#L392-L436)
- `parser.js`: no deps
    + monadic parser combinator library, used to write `latex.js` in such a way that when a LaTeX command is encountered, the stream can be handed to it to be parsed by it arbitrarily
    + exactly [what it is as of <tt>0218612</tt>](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/parser.js)
        * in fact, was copied out to https://github.com/jayferd/parsimmon#readme, should probably just use that as an `npm` dependency

Discussion
----------
I'm not sure this can actually work, currently `publicapi.js` and `rootelements.js` both hardcode in `Root{Math,Text}Block`, I'm hoping some kind of like, `RootCmds` registry in `commands.js` will work.

I'm also iffy on the thing where the LaTeX parser isn't part of the core but every command has to implement `Node::parser()`. I'm thinking of having a 4th kind of piece: an "extension", a term I like because it doesn't imply being self-contained like "add-on" does, which, say, `Node::parser()` and `Node::text()` and maybe even `Node::latex()` would be. The idea being that an extension isn't part of MathQuill core, but nodes can implement a protocol to support extended functionality (extended past provided by core, that is). I don't think that's possible with LaTeX commands since I think the command registry has to lookup based on that, but that'd be nice too.

Another thing I completely forgot about when I wrote this: the browser DOM events handling varies by environment: text and math mode treat Spacebar differently.

This architecture doesn't solve the big problem with the current architecture, which is that cross-command features are mish-mashed together and spread out between `rootelements.js`, `cursor.js`, and one feature that's separated out into its own file, `latex.js`; in this architecture, they're moved from `rootelements.js` to `events.js`, but for features that aren't exposed in the public API, the `cursor.js`/`events.js` line is still just as arbitrary. In fact, I think all the features used by both `events.js` and the public API would actually just be thinly wrapped in the public API. In that case, why not organize around features first, and within each feature module, separate code for high-level API calls and event listeners that call the high-level API. (This grew from the "extensions" idea above.) Hence, a better architecture proposal:

Terminology:
- The **edit tree** is MathQuill's heirarchical object representation of math and text, anologous to how the DOM represents the HTML document. (Old documentation referred to this variously as the "math tree", the "fake DOM", or some combination thereof, like "math DOM".)
- A **control sequence** (as coined by Donald Knuth, the creator of TeX; in the LaTeX community, more commonly called a "macro", also commonly called a "command") is a token in TeX consisting of a backslash followed immediately by any one character, or any contiguous sequence of letters. Does stuff, for example, `\forall` prints the "for all" symbol, and `\sqrt 2` prints a square root radical and overline around the 2.
- A **feature** is a unit or module of externally-facing functionality, exposed by the API or interacted with by typists. There are 2 disjoint categories of features, "commands" and "services".
- A **command** is a class of node objects in the tree linked to visible HTML DOM nodes, like `Fraction` or `SquareRoot` or the "for all" symbol. Unlike loose usage in the LaTeX community, where `\ne` and `\neq` (which print the same symbol) might or might not be considered the same command, in the context of MathQuill they are considered to be different control sequences for the same command.
- A **service** is a feature that applies to all or many commands, like typing, moving the cursor around, LaTeX exporting, LaTeX parsing. Note that each of these varies by command (you do slightly different things depending on what command you're typing, moving the cursor into/out of, or exporting as LaTeX, etc), cue polymorphism.

Right now [<tt>cursor.js</tt> (as of <tt>0218612</tt>)](https://github.com/mathquill/mathquill/blob/0218612e4126bca791f1c396fae2277778576790/src/cursor.js) has a subtle stink: methods on `Cursor` fall into 2 categories, low-level manipulation of the cursor object that clearly belongs nowhere else, and high-level edit actions that happen to involve the cursor. The latter follow a funny pattern where they delegate to methods on nodes in the tree, which turn around and call methods on the cursor again (but only low-level manipulation ones).

I propose that `Cursor` methods only manipulate the cursor itself, and high-level methods that delegate to the tree belong on a new `Controller` class. `Controller` shouldn't be defined all in one file though, rather, services should be modularized and each service module should do `Controller.open` (kinda like [<tt>interaction.js</tt> as of <tt>46efaba</tt>](https://github.com/mathquill/mathquill/blob/46efabad1b473500ff5e86ad05da77b455a39007/src/interaction.js)).
