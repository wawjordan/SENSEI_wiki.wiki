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
A direct approach that does not require you to wait for the image to build locally is to pull our pre-built version from Docker Hub. This can be done by running the following command within a command line:

`docker pull nrand/sensei:latest`

This should pull the latest SENSEI image from our repository on Docker Hub, and when you navigate into Docker Desktop you should see the image there ready for you to use!

## Creating Your Container
In order to actually utilize our new SENSEI image, we are going to have to create a container based on it. This can be done either directly from the command line, or through Docker Desktop: both approaches will be outlined below:

### Command Line Generation
To generate your Docker container through the command line, we just have to run the following command:

`docker create -i -t --name Sensei nrand/sensei`

This will create your docker container and it will now appear on Docker Desktop. If you did not pull the image from Docker Hub make sure to replace "nrand/sensei" with whatever you called your locally built image. The name of your container can also be modified by replacing "Sensei" with your desired name. Further customization and options are available and can be found at the following link: https://docs.docker.com/engine/reference/commandline/create/

### Docker Desktop Generation
This is my preferred method as it is very straightforward and simple. Just navigate into the "Images" page within Docker Desktop where you should see your new SENSEI image listed. Hover over it and click the "Run" button and follow the brief steps regarding manual customization such as custom naming that follow, and then your container will be created! You can go check it out on the "Containers" page to ensure that it went through!

![image](https://user-images.githubusercontent.com/56923966/193469697-4035a365-f19e-47f2-8cd7-aca990b5b53e.png)




