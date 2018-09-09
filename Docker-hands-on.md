## Notes

Make sure the Docker Engine is running!. You can install it following the instructions provided [here](). 

## 1. Build an image from a Dockerfile

The first step is to write a Dockerfile with the instructions to build a Docker image. Imagine that you want to use Docker to run an R script ( ``script.R``) that carries out a particular task. In our example, this task will be simply to plot the histogram of a list of numbers (you can check the script [here]()). Therefore, you will need to write a Dockerfile that has R installed, in order to run your script!

___Task 1:___ Use the ``nano`` editor to write a file with the following content __in the Docker hands-on folder__. Substitute ``you`` and ``your_email`` by your name and email, and add also a description line instead of ``your_description``
___Hint:___ Name it ``Dockerfile``! Your folder should contain also the files `data.txt` and ``script.R``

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

ADD script.R /scripts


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

Maybe it is more intuitive to run the container interactively. The command ``docker run -it <image>`` moves you _within_ the container. What's inside? Check the path of ``script.R`` You can exit the container using ``exit``. Note any changes you do in this mode will be discarded when exiting.

___Task 4:___ Run ``Rscript script.R --help`` both
___Task 4:___
Hint:


## 3. Device mount and working directory

## 4. Exercises

___Exercise 1:___ 
- Make a local repo in the Docker hands-on folder, stage and commit the changes using ``Git``.
- Push the commits to a remote GitHub repo named `docker_HandsOn`