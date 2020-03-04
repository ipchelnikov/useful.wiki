# General commands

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

# GNU Tools

**screen** - Screen or GNU Screen is a terminal multiplexer. In other words, it means that you can start a screen session and then open any number of windows (virtual terminals) inside that session. Processes running in Screen will continue to run when their window is not visible even if you get disconnected.

**ZSH** - Oh My Zsh is a delightful, open source, community-driven framework for managing your Zsh configuration. It comes bundled with thousands of helpful functions, helpers, plugins, themes, and a few things that make you shout...

