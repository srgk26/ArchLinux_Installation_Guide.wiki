This is a very brief guide to introduce new Linux users to the Linux terminal and the basic terminal commands that would hopefully help during the Arch Linux installation process.

The Linux terminal is basically the command line interface to the Linux kernel, ordinarily using 'Bash' as the shell. Therefore, typical Linux terminal commands would be in the Bash language. Since the command line interface provides the complete, unrestricted access of the kernel and the operating system to the user, and Linux is all about customisations and control, terminal usage among Linux users is commonplace.

Hopefully this very overview would introduce some of the very basic terminal commands that would help you work your way around during the Arch Linux installation process. For Mac users, the terminal is already pre-built into the Mac OS that is similar to the Linux terminal, and much of these commands would also work in the Mac terminal.

## Terminal prompt

First off, the terminal prompt would look similar to this:

```
[user@pc ~]$
```

The '$' dollar sign signifies that the user is on an unprivileged, interactive shell mode. This means that the command line usage is restricted to make any root level changes.

The ~ tilde character denotes the home directory, which is the default working directory. When this working directory changes, the ~ character would be replaced with the new directory name.

Typing `[user@pc ~]$ su`, followed by your password when prompted, would change the prompt to look more like this:

```
[pc user]#
```

The '#' hash sign signifies that the user is on a privileged, interactive shell mode. This means that the command line usage is unrestricted to make any root level changes. Great care should be taken when on this mode, as any mistake may cause system-wide breakages.

the '#' hash sign in the middle of the code however, even if the prompt starts with '#', signifies the comment character. This means that all strings (i.e. words) after the '#' commend character would be ignored by the bash shell.

## Basic terminal commands

The following is a very brief list of the basic terminal commands. Familiarising with these would be useful to make the terminal experience more comfortable during the installation process:

```
[user@pc ~]$ cd /path/to/dir ## changes working directory to desired directory
[user@pc ~]$ cd ~ ## Changes working directory to home directory
[user@pc ~]$ pwd ## Prints current working directory, displaying the absolute path
[user@pc ~]$ ls ## Lists all files and folders in working directory
[user@pc ~]$ ls -a ## Lists all files and folders in working directory, including hidden files/directories
[user@pc ~]$ ls -lh ## Lists all files and folders in working directory with additional useful information
[user@pc ~]$ ls -lah ## Lists all files and folders, including hidden files/directories, in working directory with additional useful information
[user@pc ~]$ cd .. ## Changes working directory one level higher
[user@pc ~]$ mkdir ## Creates new, empty directory within working directory
[user@pc ~]$ rmdir ## Deletes an empty directory within working directory
[user@pc ~]$ rm ## Deletes a file
[user@pc ~]$ rm -r ## Deletes a folder recursively
[user@pc ~]$ rm -rf ## Force delete a folder recursively
[user@pc ~]$ ls | grep [string] ## files/folders listed with the 'ls' command gets 'piped' into the 'grep' command, which essentially matches your [string] with any occurrences of the string in the 'ls' output.
[user@pc ~]$ echo Hello, world! ## Prints "Hello, world!" onto the terminal
Hello, world!

[user@pc ~]$ greeting="Hello, World!" | echo $greeting ## Prints "Hello, world!" on the screen. The '$' signifies substitution, in this case substituting the variable "greeting" into the command 'echo $greeting"'
Hello, world!

[user@pc ~]$ nano ## Opens the nano text editor
[user@pc ~]$ nano file.txt ## opens the nano text editor with the name 'file.txt'
[user@pc ~]$ vim ## opens the vim text editor
[user@pc ~]$ vim file.txt ## opens the vim text editor with the name 'file.txt'
```

## Text editors

Text editors are extremely useful in the terminal whenever a file needs to be edited on the fly. 3 of the most popular in-built text editors are vim, emacs and nano. This this tutorial, we shall just very briefly introduce 2 of them.

When the nano text editor is used, type:
```
ctrl + O --> Saves changes of the file (change the file name if needed)
ctrl + x --> Exit text editor
```

When the vim text editor is used, type:
```
i --> Write any text in the file
esc --> Press the 'esc' button to exit the 'insert' mode into the 'command' mode
:q --> Exit text editor if no changes were made
:q! --> Exit text editor if changes were made, without saving these changes
:wq! --> Save changes and exit text editor
:r! [command] --> Reads output of command; replace command with command. For example, `:r! ls` reads the output of `ls` into the vim text editor file.
```

## Manual/help pages

The terminal commands introduced above are a very small subset of the total commands used for the Linux terminal, and growing. The manual/help pages for commands provides a thorough usage instructions of the commands. These manual/help pages could be accessed with:

```
[user@pc ~]$ man [command]
[user@pc ~]$ [command] --help
```

Try one or the other. The only difference between the `man` and the `--help` commands would be in that the `man` command is normally for commands that have been integrated natively into the Linux kernel, while `--help` is typically for everything else.

Hopefully these give you a little head start into the Arch Linux installation procedure, and post-installation usage.