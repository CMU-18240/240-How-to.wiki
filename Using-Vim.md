## General Usage
Vim is a very powerful editor that is installed on nearly every Unix-like machine you log into. This makes it a good tool to learn because it is so portable. Several good tutorials exist, including `https://www.openvim.com/`, and the VimTutor (run `vimtutor`).

## How do I exit vim?
See [here](https://stackoverflow.com/questions/11828270/how-do-i-exit-vim) and [here](https://github.com/hakluke/how-to-exit-vim)

## Other Tips and Tricks


## Syntax Highlighting
Due to the old Vim version on the ECE machines (7.4), Vim does not have syntax highlighting for SystemVerilog. We can add this functionality by executing the following commands:
1. Create the required directories:

`mkdir --parents ~/.vim/syntax ~/.vim/ftdetect`

2. Copy all of the needed files into these folders:

`cp /afs/ece.cmu.edu/class/ece240/lib/sverilog-vim/verilog.vim ~/.vim/syntax/`

`cp /afs/ece.cmu.edu/class/ece240/lib/sverilog-vim/systemverilog.vim ~/.vim/syntax/`

`cp /afs/ece.cmu.edu/class/ece240/lib/sverilog-vim/verilog-detect.vim ~/.vim/ftdetect/`

Credit to Michael Crotty for making these files!
