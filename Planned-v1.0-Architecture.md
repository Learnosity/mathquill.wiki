![Dependency Graph](http://i.imgur.com/xV1k8wS.png)

### Core
- `tree.js`: no deps
    + almost exactly what it is as of 0218612e4126bca791f1c396fae2277778576790
    + base classes of the edit tree: only doing tree manipulation with these adopt/disown methods guarantees well-formedness of the tree.
- `cursor.js`: depends on `tree.js`
    + pretty much what it is as of 0218612e4126bca791f1c396fae2277778576790
    + `Cursor` and `Selection` subclasses of `Point` and `Fragment`, respectively, representing the current cursor or selection position in each edit tree
        * sort of singletons, since there should only be one per edit tree and no two instances should ever interact, but technically not singletons since there may be any number of instances per JS environment
    + `Cursor` exposes methods representing high-level edit actions on the edit tree, implemented in terms of delegating to the appropriate method on the appropriate surrounding `Node`
- `commands.js`: no deps
    + will have a global map of character and LaTeX commands for dependency inversion, so that commands can be defined independently of feature modules like LaTeX parsing that use them; may be as simple as just `var CharCmds = {}, LatexCmds = {};`
    + NOT what is in `commands.js` as of 0218612e4126bca791f1c396fae2277778576790, except maybe the first line of code