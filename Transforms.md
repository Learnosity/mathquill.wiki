CSS 2D transforms are used to stretch and scale parens and the square root radical in `src/commands.js`

These are not supported in IE &lt;9, but IE &gt;=5.5 have [Matrix Filters](http://msdn.microsoft.com/en-us/library/ms533014(v=VS.85%29.aspx) that can do arbitrary 2D transforms, too. Unfortunately, used naively they alias horribly, but I figured out two tricks:

- rather than stretching with the matrix filter, which rasterizes the text first and hence results in aliasing, set a larger `font-size` which expands the text as vector images described by the font before rasterizing when shrinking with the matrix filter
- inspired by [this](http://www.useragentman.com/blog/2010/09/02/how-to-make-cleartype-font-face-fonts-and-css-visual-filters-play-nicely-together/), I discovered that setting a background causes it to anti-alias almost perfectly (normal text is actually [even better](http://en.wikipedia.org/wiki/Subpixel_rendering), but negligibly)

Results: http://jsfiddle.net/u2GUr/3/ [<img src="IE8_matrix_filter_anti-aliasing.png" width=400 valign=middle> (Click to enlarge)](IE8_matrix_filter_anti-aliasing.png)

Attempts to anti-alias with a transparent background failed: http://jsfiddle.net/9V5Gs/2/ [<img src="IE8_matrix_filter_transparent_background.png" width=400 valign=middle> (Click to enlarge)](IE8_matrix_filter_transparent_background.png)
