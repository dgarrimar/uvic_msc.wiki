### Notes

Make sure the Docker Engine is running!. You can install it following the instructions provided [here]()

### 1. Build image from Dockerfile

The first step is to write a Dockerfile with the instructions to build a Docker image. Imagine that you want to use Docker to run an R script ( ``script.R``) that carries out a particular task. In our example, this task will be simply to plot the histogram of a list of numbers (you can check the script [here]()). Therefore, you will need to write a Dockerfile that has R installed, in order to run your script!

___Task 1:___ Use the ``nano`` editor to write a file with the following content __in the Docker hands-on folder__. Substitute ``you`` and ``your_email`` by your name and email, and add also a description line instead of ``your_description``
___Hint:___ Name it ``Dockerfile``! Your folder should contain also the files `data.txt` and ``script.R``

```bash
FROM debian:stable

LABEL maintainer "you <your_email>" \
      version "0.1" \
      description "your_description"

RUN apt-get update && apt-get install -y r-base

RUN mkdir /scripts

ADD script.R /scripts
``` 

___Task 2:___ Build a Docker image using your Dockerfile:  
```bash
docker build -t <image> .
```
___Hint:___ Give it the name you want!

### 2. Run container

### 3. Device mount and working directory