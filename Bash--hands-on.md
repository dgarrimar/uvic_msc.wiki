
## General commands
- `man <command>` shows the help page for a given command
- `clear` (`CTRL + l`) clears content on window

## Basic directory commands
- `mkdir <dirname>` makes a new directory
- `rmdir <dirname>` removes an empty directory, `rm -rf <dir>` removes a non-empty directory 
- `cd` changes to home, `cd <dirname>` changes directory to `<dirname>`, `cd ..` changes to the upper directory.
- `pwd` prints your current path

## Basic file commands
- `ls` lists your files in current directory, `ls <dir>` to list files in a specific directory. `ls -l` lists your files in 'long format', which contains the size of the file, the owner, the permissions, and when it was last modified. `ls -a` lists all files, including hidden files (name beginning with '.')  
- `touch <filename>` creates an empty file 
- `cat <filename>` prints file raw content 
- `more <filename>`, `less <filename>` shows the first part of a file (move with space and type `q` to quit)
- `head <filename>`, `tail <filename>` outputs the first/last `-n` lines of file (default: 10 lines) 
- `nano <filename>`, `vim <filename>`   opens a file in nano/VIM text editor, creates it if it doesn't exist
- `mv <filename1> <dest>` moves a file to destination, behavior will change based on 'dest' type (dir: file is placed into dir; file: file will replace dest -useful for renaming-)  
- `cp <filename1> <dest>` copies a file
- `rm <filename>` removes a file 
- `diff <filename1> <filename2>` compares files, and shows where they differ
- `wc <filename>` tells you how many lines, words and characters there are in a file. Use `-lwc` (lines, word, character) to ouput only one of those.
- `chmod -options <filename>` lets you change the read, write, and execute file permissions 
- `gzip <filename>`, `gunzip <filename>` compresses/uncompresses files using gzip algorithm
- `zcat <filename>` shows the content of a gzipped file without actually having to gunzip it
- `grep <pattern> <filename>`  returns the lines of _filename_ where there is a match for _pattern_. `grep -v` returns the lines that _don't_ match the pattern. Other useful options are `-w`, `-F` or `-f`. See `man grep` for more details.
- `cut -d <delimiter> -f <field(s)> <filename>` from `<filename>`, `<delimiter>`-separated, prints only the `<field(s)>` fields.
- `sort <filename>` orders the lines of a file. Interesting options are `-k`, `-n`, `-g` or `-V`. See `man sort` for details.

## Other useful commands
`wget <url>`, `curl <url>`  downloads file

## sed

## awk

## Basic bash programming
### variables
### if/else statements
### while and for loops