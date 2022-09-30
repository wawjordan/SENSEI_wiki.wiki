# Setting Up SENSEI With Docker
## What is Docker?
Docker is a software platform similar to a virtual machine, which allows a simple way to separate development from infrastructure, and quickly develop, ship, and deploy. It creates a bare-bones instance of a standardized environment that strips away the need for integration with different hardware, these instances are called **containers**. Containers are great, as everybody has their own unique one which has the same exact packages installed (which means the code will run the same every time). Then they are able to customize it in the future to meet their particular preferences. Another crucial component of the Docker structure is an **image**, which is basically a read-only template with instructions for creating a Docker container.

## Installing Docker
To get started we need to install Docker onto your machine. To do this, visit the following link and install whatever version of Docker Desktop corresponds to your current OS: https://docs.docker.com/get-docker/. Follow the default setup steps and install the software. Launch it once it is completely installed and you're already halfway there!

## Getting The Docker Image
Our next step is to get the image for the SENSEI container onto your machine. This can either be done by building the Dockerfile that is included on the repo here manually, or by pulling the pre-built version from our Docker Hub repository (recommended). Both ways are outlined below and will get you the same result (unless you choose to modify the Dockerfile for any reason such as wanting to use an alternative Linux distribution), so feel free to do whichever one suits you!

Note: Make sure that Docker Desktop is running prior to moving on to further steps, if you do not have it running you may receive errors running any Docker commands.

### Building Image Manually
In order to build the image manually, you first need to have the SENSEI repository cloned locally onto your machine, this is in order to access the Dockerfile. Once you have this done, navigate into the main directory for SENSEI and run the following command:

`docker build -t sensei:latest .`

This will start the build process for the SENSEI image which will take around 3-5 minutes. Once it completes your image has been created and you should be able to navigate over to the Docker Desktop and see it under the "Images" tab.
### Pulling Image From Docker Hub
