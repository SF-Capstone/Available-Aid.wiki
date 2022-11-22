# Prerequisites

[Install Docker](https://www.docker.com/) according to your operating system requirements. Run the test container provided by docker to ensure you have a working installation.

# Building the Image

This section outlines how to build a new Docker image from the app's source code.

## Credentials

The standard credential setup outlined in [Setting up the development environment](https://github.com/SF-Capstone/Available-Aid/wiki/Setting-up-the-development-environment#credentials) needs to be tweaked to keep our Dockerfile clean and simple.

Move `cacert.pem` from your PHP install location to the app root folder. Then, move `php.ini` to the same location and update the absolute path in `php.ini` to the new location of `cacert.pem`.

For example:
```
curl.cainfo = "/home/myuser/workspaces/Available-Aid/cacert.pem"
```

## Building

To build a new image from the source code run the following from the app root directory:
```
docker build . --no-cache -t available-aid
```

You will be able to see your new image by running `docker images`

```
❯ docker images
REPOSITORY                       TAG       IMAGE ID       CREATED       SIZE
available-aid                    latest    1538bdf21385   4 days ago    745MB
```

# Running

To spin up a container with your new image, use `docker run`. You can use the following command to spin up a container with the name `available-aid` from your image that forwards port 8000 on your machine to the container's port 8000 and runs in a detached state.

```
docker run -dp 8000:8000 --name available-aid available-aid
```