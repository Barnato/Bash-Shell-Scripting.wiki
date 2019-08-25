### How to make a simple bash script (Mac)

Highlevel steps:

Every time you want to create a Bash Shell script you start by opening a new Bash script file in the TextEdit or any other text editor. Type your script and then you save it.


Taken from [How to make a simple bash script (Mac) ](https://www.hastac.org/blogs/joe-cutajar/2015/04/21/how-make-simple-bash-script-mac)

1. The first step to make a simple bash script is writing the script.
2. Open Text Edit, found in Applications, once in Text Edit, click “New Document”.
3. Next, write the Bash Script, as below:

` #!/bin/bash`

 `echo hello world`

4. Select “Format” from the Menu and then click “Make Plain Text.” 

5. Next click “File” and then “Save.”

![Shell](https://www.hastac.org/sites/default/files/1st.png)

6. Name it whatever you would like, but remember how you typed the name because we are going to be using that exact name in the terminal.

7. Name it “FirstScript”, save it in my Documents folder.

8. Also you have to uncheck the box that says “If no extension is provided, use ‘.txt’.” You should see a terminal with `#!/bin/bash`

9. Next you are going to open the Finder.

10. Search for the name of the script you just wrote, or navigate to the file. Once you found it, right click on it (CTRL + click) and click “Get Info”.

11. Look on the very bottom right of the opened info window, and you will see a Lock icon that should appear locked.

12. Click it, and if you have a password on your computer it will ask you for your password to unlock it, otherwise it will just unlock.

13. Once that is done, you have to open Terminal and navigate to the folder you put the document in.

14. In the terminal, for my case, I am going to type in

`cd documents`

15. Now we have to change the file we saved to an executable file. Type in chmod 700(file Name). I’m going to type in 
`chmod 700 FirstScript`

Note: Chmod 700 (chmod a+rwx,g-rwx,o-rwx) sets permissions so that, (U)ser / owner can read, can write and can execute. So Chmod 700 will change it into an executable file.

16. Now type in ./(File Name). Im going to type in

`./FirstScript`

You should see “Hello World” printed out.