# 1. Hello Git

Git is a software that allows you to keep track of changes made to a project over time. Git works by recording the changes you make to a project, storing those changes, then allowing you to reference them as needed. 

Let's create a folder called `git_hands_on` and move to it. Then, you can use `nano` to create a bash script called `seqClass.sh` with the following content: 

```shell
#!/bin/bash
if [[ $1 =~ ^[ACGTU]+$ ]]; then
  if [[ $1 =~ T ]]; then
    echo "The sequence is DNA"
  elif [[ $1 =~ U ]]; then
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


