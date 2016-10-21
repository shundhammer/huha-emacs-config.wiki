# huha-emacs-config

This is a repository with my Emacs configuration. A number of colleagues have been using this over the years already; now here it is as a GitHub repo.

The license is Freeware under the [WTFPL](https://en.wikipedia.org/wiki/WTFPL).
Life is too short to care about legalese bullshit for stuff like this.

Similarly to my [huha-dotfiles](https://github.com/shundhammer/huha-dotfiles) repo,
this can be used directly in the home directory.

See [here](https://github.com/shundhammer/huha-dotfiles/wiki/Direct-Use-in-the-Home-Directory)
how to do that.


## Byte-compiling the files

Only the List source files (*.el) are supplied in this directory. For better efficiency, it is recommended to byte-compile them:

    [sh @ balrog] ~ 2 % emacs ~/.emacs-config

    C-u 0 M-x byte-recompile-directory

    (refresh dired buffer with 'g')

**Caveat:** Emacs will not recognize when a source .el file is newer than its byte-compiled .elc counterpart, so it is advised to do that every time the Git repo has changed.


## Emacs window colors under X11

Some colors in some parts of the Emacs window may not show up as desired; in that case, you might need to set some X resources.

Use my [.Xdefaults](https://github.com/shundhammer/huha-dotfiles/blob/master/.Xdefaults) file or the relevant snippets from that and don't forget to load it either with the `xrdb` command or via the [.xprofile](https://github.com/shundhammer/huha-dotfiles/blob/master/.xprofile) file.

Both files are available from my [huha-dotfiles](https://github.com/shundhammer/huha-dotfiles) repo.