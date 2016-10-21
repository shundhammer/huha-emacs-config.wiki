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


## Customizations you might have to do

- E-mail address in `~/.emacs` -- use mine at your own peril ;-)
- colors in ~/colors.el and ~/.emacs (use `M-x customize`) if you don't like burlywood

Create your own GitHub fork of the repo to do that. You might want to create your own branch in your forked repo to make it easier to keep track of your changes.


## Changes to ~/.emacs

Notice that every time you save settings from `M-x customize` (also available via menu) within Emacs, it will write a blob of Lisp variables to the `(custom-set-variables ...)` section of your `~/.emacs` file, so Git might notify you about changes there. That's alright, and you might want to check in those changes.


## Forking and setting up multiple GitHub repos

### One-time setup:

- Create your own fork of the repo with the GitHub web interface

- Clone your fork to a local directory, using `mine` as the name of your fork:
  
    `git clone -o mine git@github.com:myusername/huha-dotfiles.git`

- Alternatively, do a default clone and rename your fork to make clear which is which:

    `git clone -o mine git@github.com:myusername/huha-dotfiles.git`

    `git remote rename origin mine`

- Add the original repo as an additional remote repo, using `upstream` as its name:

    `git remote add upstream git@github.com:shundhammer/huha-dotfiles.git`


### Updating

This is what you should do every once in a while to get all the latest changes from the original upstream repo:

    git fetch --all
    git rebase upstream/master

This will fetch data from all remote repos, from upstream and from yours, rebase your local working copy so it now contains the latest changes from upstream and your changes on top of that.

If there were no conflicts or problems (or after you fixed them), push the result to your remote GitHub repo:

    git push mine


## What about ~/.emacs.d ?

This is where Emacs stores temporary data, so it would not be a good idea to add it to this repository.
