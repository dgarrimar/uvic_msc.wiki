Use the `nano` text editor to create a bash script named `run.sh`, where you will store all the commands needed to accomplish each of the following tasks. Use `#` to add comments in the script explaining what each command does, as in this example:

```shell
## Author: Diego Garrido
## Date: 01/09/2018
## Bash Hands-On

## Task 1
cd /home/dgarrimar  # I go to my home directory 
mkdir newFolder     # I create a new folder named 'newFolder'
# [...]

```

## 1. Basic directory commands

___Task 1___
Here you can practice the commands `cd`, `cp`, `ls`, `mkdir`, `mv`, `pwd` and `rmdir`

- Go to your home directory and create a folder named `bash_HandsOn`.
- Store your `run.sh` file in the `bash_HandsOn` folder. 
- Within it, create a folder named `task_1`
- Within `task_1`, make 5 subdirectories, named `bin`, `input`, `output`, `logs` and `trash`
- List the content of `task_1` folder (_long format_, including hidden files)
- Copy the `trash` directory to `trash2`
- Rename the `trash` directory to `trash1` 
- Remove the `trash2` directory

## 2. Basic file commands

___Task 2___
Here you can practice the commands `cp`, `ln -s`, `mv`, `rm`, `touch` and `wget`

- Download the file ___X___ into the `task_1` folder
- Rename the file you just downloaded to `input.tsv` and move it to the `input` folder
- Make a symbolic link of the file in in the `trash1` folder, named `input_symlink`
- Make a copy of the file in the `trash1` folder, named `input_copy.tsv`
- Create an empty file within the `trash1` folder, named "IAmLearningSomeBash"
- Remove the `trash1` folder, together with its content

___Task 3___

___Task 4___

___Task 5___


## I/O redirection

___Task 6___

## 3. Other commands

___Task 7___

## 4. sed

___Task 8___

## 5. awk

___Task 9___

## 6. variables

___Task 10___

## 7. if/else statements

___Task 11___

## 8. while and for loops

___Task 12___

## 9. Exercises

## 10. Additional resources