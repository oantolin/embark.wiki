Welcome to the `embark` wiki!

Most of the documentation for `embark` is in the [project README](https://github.com/oantolin/embark/blob/master/README.org).

Additionally there is documentation on the [[default actions]] and some suggested [[additional actions]] and [[additional configuration]].

## Modest Embark Benefits

- More available bindings: E.g., the [titlecase](https://github.com/duckwork/titlecase.el) package adds commands `titlecase-line` and `titlecase-region` and the `embark-heading-map` and `embark-region-map` are really convenient bindings for them as opposed to precious `C-c LETTER` bindings.
- Consistency:  `[embark-act] h` provides help for all kinds of different targets and `[embark-act] t` transposes regions, sentences, paragraphs and s-expressions compared to their standard bindings which are less consistent.
- Discovery: Emacs has lots of little-known commands that often don't have bindings.  Embark exposes these at opportune times.  E.g., the region map contains `align`, `whitespace-cleanup-region`, `apply-macro-to-region-lines`, `calc-grab-region`, `vc-region-history`, and `repunctuate-sentences` among others and entire keymaps for sorting and encoding.  Even if  I knew of these commands and they had bindings, I might use them infrequently enough not to remember them, embark makes it easier to find and learn them.
- Small savings: `[embark-act] h` on a symbol saves a `RET` compared to the standard equivalent `C-h o`.  `[embark-act] w` works if point is in the middle of a symbol, saving moving to its beginning compared to `M-w`.  This is even more useful for an unbound command like `delete-region` which is bound to `[embark-act] DEL`.

