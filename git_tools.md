# Introduction to Git: commands, clients and tools

## Git commands

Git can be used directly from the terminal command line. To learn about the commands a recommended tutorial can be found in [Git Tutorial](https://www.atlassian.com/git/tutorials).


## Git clients 

Git recommended clients are [GitKraken](https://www.gitkraken.com/download) and [SmartGit](https://www.syntevo.com/smartgit/download/). They both are free for non-commercial use.


## Git tools

A recommended diff tool for files or repositories comparison is **Meld**, to install it in Ubuntu:

<pre>$ sudo apt-get install -y meld</pre>

To set **Meld** as **difftool** 

<pre>$ git config --global diff.tool meld</pre>

If I am in branch **develop** and I want to see what is different between this and branch **master**, I can run this:

<pre>$ git difftool -d master</pre>

or

<pre>$ git difftool -d develop..master</pre>

You can also set **Meld** as your Git **difftool** or **mergetool** modifying the `.gitconfig` file:

Set as **difftool**
```
# Add the following to your .gitconfig file.
[diff]
    tool = meld
[difftool]
    prompt = false
[difftool "meld"]
    cmd = meld "$LOCAL" "$REMOTE"
```
Set as **mergetool**
```
# Add the following to your .gitconfig file.
[merge]
    tool = meld
[mergetool "meld"]
    # Choose one of these 2 lines (not both!) explained below.
    cmd = meld "$LOCAL" "$MERGED" "$REMOTE" --output "$MERGED"
    cmd = meld "$LOCAL" "$BASE" "$REMOTE" --output "$MERGED"
```