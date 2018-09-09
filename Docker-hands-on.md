## Notes

Make sure the Docker Engine is running!. You can install it following the instructions provided [here](). 

## 1. Build an image from a Dockerfile

The first step is to write a Dockerfile with the instructions to build a Docker image. Imagine that you want to use Docker to run an R script ( ``script.R``) that carries out a particular task. In our example, this task will be simply to plot the histogram of a list of numbers (you can check the script [here]()). Therefore, you will need to write a Dockerfile that has R installed, in order to run your script!

___Task 1:___ Use the ``nano`` editor to write a file with the following content __in the Docker hands-on folder__. Substitute ``you`` and ``your_email`` by your name and email, and add also a description line instead of ``your_description``
___Hint:___ Name it ``Dockerfile``! Your folder should contain also the folders ``data`` and ``scripts``, with the files ``data.txt`` and ``script.R``, respectively

```bash
FROM debian:stable

LABEL maintainer "you <your_email>" \
      version "0.1" \
      description "your_description"

# Install R
RUN apt-get update && apt-get install -y r-base

# Install R package 'optparse'
RUN R -e 'install.packages("optparse", repos = "http://cloud.r-project.org/")'

RUN mkdir /scripts

ADD scripts/script.R /scripts


``` 

Now we are ready to build a Docker image.

___Task 2:___ Build a Docker image using your Dockerfile:  
```bash
docker build -t <image> .
```
___Hint:___ If we wanted to push our image to [DockerHub]() we should name it ``username/repository:tag``, however you can give it the name that you want! You can list your image(s) using ``docker image ls``. Note the default _tag_ for the last image is ``latest``.

## 2. Run a container

Once the image is built, we can run any command __within__ the container. 

___Task 3:___ Run a `ls` command using the image you just built. What happens?
___Hint:___ ``docker run`` creates a container from your image, runs your command and stops the container.

```bash
docker run <image> ls
```

Maybe it is more intuitive to run the container interactively in order to understand what is happening. The command ``docker run -it <image>`` _moves you within_ the container. What's inside? Check the path of ``script.R`` You can exit the container using ``exit``. Note any changes you do in this mode will be discarded when exiting.

___Task 4:___ Run ``script.R --help`` outside the container (locally) and inside the container (both interactive and non-interactive mode).
___Hint:___ You need to provide execution permissions to ``script.R``, and to add the ``scripts`` folder to the ``PATH`` environment variable (you already know how to do it _outside_ the container!). However, how to do it _inside_ the container? Just modify your ``Dockerfile`` to include the following statements:

```bash
RUN chmod +x /scripts/script.R      # Give execution permissions to script.R
ENV PATH="$PATH:/scripts"           # Add /scripts folder to the PATH environment variable
```

and build again your image! Note the previous commands are _cached_.

## 3. Device mount and working directory

Wow! you did it. Now we have an image that can be run (as a container) to execute our favourite script. We just need to provide an ``input`` file and have a look at the output.

___Task 4:___ Run ``script.R`` using your docker container:

```bash
docker run <image> script.R --input data/data.txt --output histogram.pdf
```
___Hint:___ You would get an error... What happened? 

```
Error in file(file, "rt") : cannot open the connection
Calls: read.table -> file
In addition: Warning message:
In file(file, "rt") :
  cannot open file 'data/data.txt': No such file or directory
Execution halted
```
It seems ``script.R`` cannot find ``data/data.txt``. Why? Because it is not there! You actually checked it before:

```bash
docker run <image> ls
```

To be able to _see_ your files and directories within the container, you first need to be in the proper working directory within it (note the default working directory in the container is ``/``). The ``-w`` option sets the working directory inside the container to the current directory. Also, you need to _mount_ your working directory inside the container. The ``-v`` option mounts the current working directory and all child folders inside the container to the same path (host_path:container_path). This is more simple than what it seems:

``
docker run -v $PWD:$PWD -w $PWD ls

#
#
#

``


If your files are in another folder, you can mount extra folders like this:

docker run -v $PWD:$PWD

## 4. Exercises

___Exercise 1:___ 
- Make a local repo in the Docker hands-on folder, stage and commit the changes using ``Git``.
- Push the commits to a remote GitHub repo named `docker_HandsOn`