Use the `nano` text editor to create a bash script named `run.sh`, where you are going to store all the commands needed to on each of the following tasks. Use `#` to add comments in the script explaining what each command does, as in this example:

```shell
## Author: Your Name
## Date: DD/MM/YYYY
## Bash Hands-On

## Task 1
echo "Executing task 1"
cd /home/dgarrimar        # I go to my home directory 
mkdir newFolder           # I create a new folder named 'newFolder'
# [...]

## Task 2
echo "Executing task 2"
# [...]

```

Make sure that you can run `bash run.sh` to reproduce exactly all the commands. Remember that you can use the command `echo` to print messages in the screen.

## 1. Basic directory commands

___Task 1___  
Here you can practice the commands `cd`, `cp`, `ls`, `mkdir`, `mv`, `pwd` and `rmdir`

- Go to your home directory and create a folder named `bash_HandsOn`.
- Within `it`, make 5 subdirectories, named `bin`, `input`, `output`, `logs` and `trash`
- List the content of the `bash_HandsOn` folder (_long format_, including hidden files)
- Copy the `trash` directory to `trash2`
- Rename the `trash` directory to `trash1` 
- Remove the `trash2` directory

___Hint___ - Store your `run.sh` script in the `bash_HandsOn/bin` folder. 

## 2. Basic file commands

___Task 2___  
Here you can practice the commands `cp`, `ln -s`, `mv`, `rm`, `touch` 

- Download the file `sample-groups.tsv` into the `bash_HandsOn` folder 
- Rename the file you just downloaded to `input.tsv` and move it to the `input` folder
- Make a symbolic link of the file in in the `trash1` folder, named `input_symlink`
- Make a copy of the file in the `trash1` folder, named `input_copy`
- Create an empty file within the `trash1` folder, named `IAmLearningSomeBash`
- Remove the `trash1` folder, together with its content

___Task 3___  
Here you can practice the commands `cat`, `cut`, `head`, `paste`, `tail` and `wc`

- Make a directory called `task_3` into `output`
- Get the top 100 lines of `input/input.tsv` and save them in `output/task_3/top100.tsv`
- Get the last 50 lines of `input/input.tsv` and save them in `output/task_3/last50.tsv`
- Check the number of lines on each file.
- Concatenate both files and save the result in `output/task_3/150together.tsv`
- Paste together two copies of the first column of the concatenated file. Save them into `output/task_3/150firstcX2.tsv`
_Hint_ - Use I/O redirection!  

___Task 4___  
Here you can practice the commands `sort`, `uniq`, `grep` and `diff`

- Make a directory called `task_4` into `output`
- Get the second column of `input/input.tsv`,  
  sort it _reversely_,  
  remove the lines containing `Adipose` or `Artery` and  
  store the unique values into `output/task_4/unique.tissues2.txt` (_Hint_ - Use the _pipe_ to conect the commands)
- Do the same with the third column, and store the output in `output/task_4/unique.tissues3.txt`
- Find the differences between both files and store them in `output/task_4/differences`. Explore the file using `less`. Which tissues are identical in both files?  

## 3. Download, (un)compress and execute
___Task 5___  
Here you can practice the commands `chmod`, `echo`, `gzip`, `tar` and `wget`

- Download the file `scripts.tar.gz` from `URL`
- Uncompress and _untar_ `scripts.tar.gz`. Move the file `usage.sh` to `bin`
- Modify `bin/usage.sh` so that it prints the required message (see  the script content)
- Add the `bin` folder to the `PATH` environment variable.
- Give execution permissions to `usage.sh`
- Run it!

## 4. AWK and SED
___Task 6___  
Here you can practice the commands `awk`, `join`, `mv`, `sed`, `sort` and `wget`

- Download the file `unknown.samples.tsv` from `URL`
- Join it with the file `sample-groups` by field 1 (sample ID) of both files, and store the output in a new file named `joint.tsv`. _Hint_ - The files should be sorted by field 1.
- Print `joint.tsv` columns in reverse order, substituting all whitespaces (` `) by underscores (`_`).
- Store the output in a file with the same name (`joint.tsv`)

## 5. Conditionals and loops
___Task 7___

- Modify `bin/usage.sh` from task 5 so that __if__ the first command-line argument is not empty, it prints ___every___ character of it. ___Otherwise___ print the message `No argument provided`

## 6. Exercises
___Exercise 1___ 
- Within `bash_HandsOn`, create a new directory called `exercises` and move to it
- Within `exercises`, create a new script called `exercise1.sh` to write the commands you are going to use to address the following questions. Comment it properly.
- Download the file `TAIR9_mRNA.bed` from `URL`. 
- Take a look at `TAIR9_mRNA.bed`, which command would you use for that? If you compress it, which command could you use to look at its content?
- Find the genes that are lying on the `+` strand of chromosome 1. How many are them?
- Considering that the exon sizes of each gene entry in file `TAIR9_mRNA.bed` are located in field number 11, get the first 10 lists of exon sizes. After the extraction, remove the last comma and print the length of the last exon (you can use `sed` and `awk` for that, respectively) How would you now reorder the records so that the first number shown is the largest exon size? Remove the repeated values.
- How would get the length of the ten longest exons in chromosome 1?
- How would you get the name of the gene and the number of exons of the ten genes with more exons in chromosome 1? (in case there were duplicates, do not show them)
