If 18-240 is your first course that uses a terminal/command line interface (CLI) (or if you're a bit rusty) then you might need to brush up!

# Terminal

This guide assumes you have already set up a terminal environment. If you have not, then run through these instructions before reading this guide:
https://github.com/CMU-18240/240-How-to/wiki/Getting-a-terminal

Keep in mind that this is a very brief overview, most of the commands have a lot more functionality than what is briefly explained here.

* ls 
     * Shows a list of all files and directories in the current directory.
* cd [directory]
     * Changes the current directory to the new directory.
     * To return to the home directory run cd ~
     * To go back a directory from the current one use cd ..
* pwd 
     * Shows path to current directory
* cp [source] [dest]
     * Copies a file or directory from the source to the destination.
     * The source file should also include the path to that file.
     * The destination is the path location that you wish to copy the file to. The destination can also be a file path to a destination file.
     * Use the -r flag to copy directories.
* mv [source] [dest]
     * Moves a file or directory from the source to the destination.
     * The source file should also include the path to that file.
     * The destination is the path location that you wish to copy the file to. The destination can also be a file path to a destination file.
     * Use the -r flag to copy directories.
* rm [file/directory]
     * Removes files or directories.
     * Files or directories removed this way cannot be restored unless it is backed up in AFS. If you need to restore a file on AFS, consult: https://computing.cs.cmu.edu/help-support/afs-backup-restore.
     * Use the -r flag to remove the contents of a directory as well.
* mkdir [directory]
     * Makes a new directory in the current directory.
* touch [file-name]
     * Creates an empty file
* [scp](https://github.com/CMU-18240/240-How-to/wiki/Copying-files-with-SCP)


# Vim/Emacs
Vim and Emacs are the two main text editors installed on the Andrew File System (AFS). It's important to know how to use at least one of these tools as you’ll be using it alot to edit code for programming assignments. If you’re looking for alternatives to these text editors or a more IDE experience, you may be interested in setting up SFTP with VScode or Sublime. To do so, you should consult these guides: 
* https://github.com/CMU-18240/240-How-to/wiki/Using-Visual-Studio-Code
* https://github.com/CMU-18240/240-How-to/wiki/Using-Sublime-Text-3

## Which to use?
* Default Vim is faster, but is less intuitive to use since by default does not allow mouse usage.
* Default Emacs is slower to load, but more intuitive to use since it allows mouse usage and has GUI buttons for save, copy and paste.

## Vim:
* To use vim to edit a file, run vim [file-name]
     * This will open up the file in the terminal.
* The default mode of vim is normal mode. In this mode, you cannot edit the file.
* To edit the file, press the i key. This puts you into insert mode, where you can edit the file as normal.
     * To return to normal mode, press the Esc key.
* To navigate the file,  use the hjkl keys or the arrow keys.
* To save, in normal mode, type :w and press enter.
* To exit the file, in normal mode, type :q and press enter.
     * You can both save and exit at the same type by typing :wq and pressing enter in normal mode
With this, you know how to use vim at a very basic level. To find more commands, you can either use this resource: https://vim.rtorr.com/ or use google.

## Emacs:
* To use emacs to edit a file, run emacs [file-name]
     * This will open up the file in a GUI. It may take some time for emacs to open.
* Emacs functions like a normal text editor. You can use your mouse or arrow keys to navigate the file and have dedicated save, copy and paste buttons.
* If you are interested in learning the shortcuts, you can use this resource: http://faculty.kutztown.edu/spiegel/UnixWorkshop/emacs_commands_list.html 
