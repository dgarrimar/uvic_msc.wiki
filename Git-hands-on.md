# 1. Hello Git

Git is a software that allows you to keep track of changes made to a project over time. Git works by recording the changes you make to a project, storing those changes, then allowing you to reference them as needed. 

Let's create a folder called `seq_analysis` and move to it. Then, you can use `nano` to create a bash script called `seqClass.sh` with the following content: 

```shell
#!/bin/bash
seq=$1
if [[ $seq =~ ^[ACGTU]+$ ]]; then
  if [[ $seq =~ T ]]; then
    echo "The sequence is DNA"
  elif [[ $seq =~ U ]]; then
    echo "The sequence is RNA"
  else
    echo "The sequence can be DNA or RNA"
  fi
else
  echo "The sequence is not DNA nor RNA"
fi
```

Let's give execution permissions to `seqClass.sh`:
```shell
chmod u+x seqClass.sh
``` 

Imagine that you have written this simple script to determine whether a sequence is RNA or DNA. To use it, you can try:
```shell
./seqClass.sh AGTG
./seqClass.sh ACGUA
```
However, you realize it has some flaws that you would like to fix:

```shell
./seqClass.sh agtg
./seqClass.sh UTUT
```

We will learn the basics of Git by using it to keep track of the changes done in this simple bash script.

# 2. Basic Git commands

###  git init 

Now that we have started working on our script, let’s turn the `seq_analysis` directory into a Git project. We do this using
```shell
git status
```
The word _init_ means _initialize_. The command sets up all the tools Git needs to begin tracking changes made to the project.  

___Task 1:___ Initialize an empty Git repo in the `seq_analysis` folder. Notice the message `Initialized empty Git repository in: /path/to/git_hands_on/.git/`  

### git status
As you modify `seqClass.sh`, you will be changing the contents of the working directory. You can check the status of those changes with 
 
```shell
git status
```
___Task 2:___ Check the status of the `seq_analysis` project. In the output, notice the file in red under untracked files. Untracked means that Git sees the file but has not started tracking changes yet.

___Hint:___ Review the basic [Git WorkFlow](link)!  

### git add

In order for Git to start tracking `seqClass.sh`, the file needs to be added to the staging area.
We can add a file to the staging area with 

```shell 
git add seqClass.sh
```

___Task 3:___ Add `seqClass.sh` to the staging are and check the status of the project. In the output, notice that Git indicates the changes to be committed with `new file: seqClass.sh` in green text. Here Git tells us the file was added to the staging area.

___Hint:___ You can use `git add *` to add all your files to the staging area.

### git diff

Remember that we wanted fix some flaws in our script. Let's convert to upper-case the input sequence. The script should look like:

```shell
#!/bin/bash
seq=$1
seq=$(echo $seq | tr a-z A-Z) # Note we just added this line
if [[ $seq =~ ^[ACGTU]+$ ]]; then
  if [[ $seq =~ T ]]; then
    echo "The sequence is DNA"
  elif [[ $seq =~ U ]]; then
    echo "The sequence is RNA"
  else
    echo "The sequence can be DNA or RNA"
  fi
else
  echo "The sequence is not DNA nor RNA"
fi
```

Since the file is tracked, we can check the differences between the working directory and the staging area with:  

`git diff seqClass.sh`

___Task 4:___ use this command to check the difference between the working directory and the staging area. 
Changes to the file are marked with a `+` and are indicated in green. 

### git commit
A commit permanently stores changes from the staging area inside the repository. To commit the changes in your file(s) you can use:

`git commit -m "user-defined message"`

___Task 5:___ Commit the changes in `seqClass.sh`.  
___Hint:___ Remember you should add the changes to the staging area before commiting using `git add filename`. You can add a brief (maximum 50 char) message in quotes using the option `-m`.  

### git log

Often with Git, you'll need to refer back to an earlier version of a project. Commits are stored chronologically in the repository and can be viewed with: 

```bash
git log
```
___Task 6:___ log a list of your commits. In the output, notice 1) a 40-character code, called a SHA, that uniquely identifies the commit (in orange), 2) the commit author, 3) the date and time of the commit and 4) the commit message.






