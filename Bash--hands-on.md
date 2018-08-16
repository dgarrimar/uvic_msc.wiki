Use the `nano` text editor to create a bash script named `run.sh`, where you are going to store all the commands needed to on each of the following tasks. Use `#` to add comments in the script explaining what each command does, as in this example:

```shell
## Author: Your Name
## Date: DD/MM/YYYY
## Bash Hands-On

## Task 1
cd /home/dgarrimar  # I go to my home directory 
mkdir newFolder     # I create a new folder named 'newFolder'
# [...]

## Task 2
# [...]

```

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
Here you can practice the commands `cp`, `ln -s`, `mv`, `rm`, `touch` and `wget`

- Download the file `sample-groups.tsv` into the `bash_HandsOn` folder (_Hint_ - use `wget`)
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
- Sort the content of `input/input.tsv` by the second column,  
  get the second column,
  remove the lines containing `Adipose` or `Artery` and  
  store the unique values into `output/task_4/unique.tissues.txt` (_Hint_ - Use the _pipe_ to conect the commands)
- Do the same with the third column, and store the output in `output/task_4/unique.tissues2.txt`
- Find the differences between both files and store them in `output/task_4/differences`. Explore the file using `less`. Which tissues are identical in both files?





- 


___Task 4___

___Task 5___

___Task 6___

___Task 7___

## 4. sed

___Task 8___

## 5. awk

___Task 9___

## 7. if/else statements

___Task 11___

## 8. while and for loops

___Task 12___

## 9. Exercises

## 10. Additional resources