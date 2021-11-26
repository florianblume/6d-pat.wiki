Here's how you can obtain the program:

## Using the AppImage

1. Download the latest release from the releases page.
2. You should now be able to run the program.

The AppImage from version 2.4.1 ships with all dependencies so you should be able to run it without any additional installs. Note though that it has been built with Ubuntu 20.04 so that's the version you need (due to glibc and some other stuff).

## Using Docker

You can use the pre-built Docker image [florianblume/6dpat](https://hub.docker.com/repository/docker/florianblume/6dpat) and run 6D-PAT by first running

    xhost +local:root

and then

    docker run -ti --rm -e DISPLAY=$DISPLAY -v /tmp/.X11-unix/:/tmp/.X11-unix -v /dev/dri/card0:/dev/dri/card0 florianblume/6dpat /6DPAT

You might have to adjust the mounted volumes for the 3D graphics to work, this is what worked for me on Ubuntu 20.04. Don't forget to mount any data directories to Docker.

## Building the Program Yourself

#### Setting up QtCreator

There shouldn't be much to do to be able to compile the program. Open the `6dpat.pro` file and run the program. If you have issues with including the OpenCV libraries try to include them manually instead of using `PKGCONFIG += opencv4`.