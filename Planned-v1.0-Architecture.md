There's 3 groups of pieces: the **backbone**, the **adaptors**, and the **commands**.
- The **adaptors** listen for browser events or expose the public API, and call methods on `Cursor` representing high-level edit actions.
- The **backbone** exposes `Cursor` to the adaptors, whose methods (representing high-level edit actions) call the appropriate methods on nodes in the edit tree, whose interfaces are defined by the backbone. The backbone also exposes a global registry of character and LaTeX commands that the adaptors may insert at the cursor's position, or in place of the current selection.
- The **commands** are subclasses of `Node` implementing the interfaces thereof as appropriate for each math command, and register themselves with the registry.

### Dependency Graph
![Dependency Graph](http://zwibbler.com/shared/3582.png)

### Backbone
- `tree.js`: no deps
    + almost exactly what it is as of 0218612e4126bca791f1c396fae2277778576790
    + base classes of the edit tree: only doing tree manipulation with these adopt/disown methods guarantees well-formedness of the tree.
- `cursor.js`: depends on `tree.js`
    + pretty much what it is as of 0218612e4126bca791f1c396fae2277778576790
    + `Cursor` and `Selection` subclasses of `Point` and `Fragment`, respectively, representing the current cursor or selection position in each edit tree
        * sort of singletons, since there should only be one per edit tree and no two instances should ever interact, but technically not singletons since there may be any number of instances per JS environment
    + `Cursor` exposes methods representing high-level edit actions on the edit tree, implemented in terms of delegating to the appropriate method on the appropriate surrounding `Node`
- `commands.js`: no deps
    + will have a global registry of character and LaTeX commands for dependency inversion, so that commands can be defined independently of feature modules like LaTeX parsing that use them; may be as simple as just `var CharCmds = {}, LatexCmds = {};`
    + NOT what is in `commands.js` as of 0218612e4126bca791f1c396fae2277778576790, except maybe the first line of code