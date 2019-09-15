## What is Docker?
Docker is a containerization platform that eases the development, deployment of applications relatively. To put it in a very simplistic way, docker is software that you run to simulate the same environment that your code would run in production in your local machine.

#### Registry
It's like the central repo for all your docker images from where you can download the docker image. Docker Hub is one such example.We can pull  an image from or push an image to the registry.

#### image
It is basically a blueprint on what constitutes your Docker container. For example, to deploy a Spark cluster you might wanna start with base Linux, install java and stuff like that. All of these requirements are baked into as an image that can be pulled from the registry or created locally from your Dockerfile.

#### container
Well, as per Docker’s documentation it is A standardized unit of software. It is an instance of an image. Basically, Container is like a lightweight, isolated virtual machine.

#### Dockerfile
Its a text file like a script which contains detailed instructions of commands you wanna run, things that you wanna download and stuff like that. We will be writing 1 of these by the end of this article.

Not let’s try to create a simple Docker image which will have an isolated environment to run your Spark application. This base image can be used to create a multi-node cluster as well

    #ARG ubuntu_version=18.04
    #FROM ubuntu:${ubuntu_version}
    #Use ubuntu 18:04 as your base image
    FROM ubuntu:18.04
    #Any label to recognise this image.
    LABEL image=Spark-base-image
    ENV SPARK_VERSION=2.4.1
    ENV HADOOP_VERSION=2.7
    #Run the following commands on my Linux machine
    #install the below packages on the ubuntu image
    RUN apt-get update -qq && \
        apt-get install -qq -y gnupg2 wget openjdk-8-jdk scala
    #Download the Spark binaries from the repo
    WORKDIR /
    RUN wget --no-verbose http://www.gtlib.gatech.edu/pub/apache/spark/spark-2.4.1/spark-2.4.1-bin-hadoop2.7.tgz
    # Untar the downloaded binaries , move them the folder name spark and add the spark bin on my class path
    RUN tar -xzf /spark-2.4.1-bin-hadoop2.7.tgz && \
        mv spark-2.4.1-bin-hadoop2.7 spark && \
        echo "export PATH=$PATH:/spark/bin" >> ~/.bashrc
    #Expose the UI Port 4040
    EXPOSE 4040
    
    
So this is a sample docker file. When we build this docker file, it creates an image. We can spin up containers using this image. Also, note that each instruction here creates an intermediate layer of the image and reuses the same layer.

##### FROM
This is the first line of your docker file(unless if you ARGs). This specifies what is the base image that you would be starting from. Here we say we are going to use vanilla Ubuntu and install our binaries on top of it.

##### ARG
This can be used if we wanna set any variable when we build the image.

    docker build --build-arg ubuntu_version=18.04

##### LABEL
As the name suggests, these are just the labels of the image that would be created.

##### ENV
This is used to set the environment variables within the containers created from this image.

##### RUN
This will run the commands specified to build that image. Here, we use this instruction to perform various operations. Also, it is a good practice to have multiline(using \ ) related RUN instructions.

##### EXPOSE 
This will expose the port within the network of the docker containers but won’t be available outside of the network of Docker containers(Multiple docker containers can be hooked up together and EXPOSE can be used for the inter-container communication).EXPOSE does not make the ports of the container accessible to the host. This comes in handy say when we need to open up ports between Spark Master and Workers in a Spark cluster.    

We will have to use docker run -p option when we run our container

    docker run -p <HOST_PORT>:<CONTAINER:PORT> IMAGE_NAME
    docker run — rm -dit -p 14040:4040 — name test001 spark-base-image

Note that we are exposing 4040 port of the docker container as 14040 and will be accessible at http://localhost:14040

#### To build a Docker image

    docker build -t spark-base-image ~/home/myrepo/

This will create an image and tags it as spark-base-image from the above Dockerfile.

##### To list all the images available    
    docker images --format "table {{.ID}}\t{{.Repository}}\t{{.Tag}}"
    
    IMAGE ID            REPOSITORY                          TAG
    c65de1d41d94        <none>                              <none>
    2c9e289dcac7        bitnami/cassandra                   latest
    38c812e92294        bde2020/spark-worker                2.4.3-hadoop2.7
    b318eae4f296        bde2020/spark-master                2.4.3-hadoop2.7
    b0aa1bedc1a4        gettyimages/spark                   latest

##### To run a docker image
There are a ton of things that we can do when we run a docker.

    docker run --rm -dit -p 14040:4040 — name mySpark spark-base

What we are telling the docker is that run a container called `mySpark` using the `spark-base` that we just created. Some of the flags that we pass here are `--rm` this will remove the docker container when we stop the container, `-dit` is kind of an important one as if we don’t pass this if our container will just start and stop. `-d` indicates to run this container in detached mode and `-i` specifies that the STDIN should be kept open so that we can use it later.

##### To get inside the container, we can use:

    docker exec -it mySpark bin/bash
    
##### To check all the containers running:  
    
    docker ps

##### To stop and remove the running container:    
    
    docker stop mySpark
    docker rm mySpark

##### To remove an image:

    docker rmi imagename
        
