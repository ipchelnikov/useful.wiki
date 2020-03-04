**VIM commands**

1. Search and replace (by a pattern)
   ```vim
   :%s/foo/bar/g
   ```

2. Highlight unwanted spaces

    Search hilight should be enabled for the following commands (:set hlsearch)
   ```vim
    " Show all tabs:
    /\t
    " Show trailing whitespace:
    /\s\+$
    " Show trailing whitespace only after some text (ignores blank lines):
    /\S\zs\s\+$
    " Show spaces before a tab:
    / \+\ze\t
   ```