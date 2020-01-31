**Working with a files**

1. Rename all files in a directory
   ```bash
   # Rename all *.foo to *.bar
   for f in *.foo; do mv -- "$f" "${f%.foo}.bar"; done
   ```

**Working with a binary**

1. How to see the currently loaded shared objects in Linux?
   ```bash
   lsof -p pid
   ```

2. Print all symbols from a binary file
   ```bash
   nm -a lib_name
   ```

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
