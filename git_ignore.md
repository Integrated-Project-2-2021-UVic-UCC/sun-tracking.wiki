Go to your _Project_ folder:

And edit the file _.git/info/exclude_ (NOTE: You can use your favourite editor, not necessarily Emacs):

~~~sh
emacs .git/info/exclude
~~~ 

Add the folders or files inside the folder to be ignored: 

~~~sh
libs/
~~~ 

Feel free to add to this list every folder that you want to ignore.

Close the text editor and run the following command: 

~~~sh
git update-index
~~~ 

The folders and files that you added to the file .git/info/exclude should not appear when typing:

~~~sh
git status
~~~  

**Alternative way**

You can also have a **.gitignore** file inside of each folder with the relative direction of the items you want to ignore.