## TESTAR Windows Docker installation

### Requirements
We need to install Docker on Windows + Windows Subsystem for Linux (WSL)
- https://docs.docker.com/docker-for-windows/install/
- https://docs.microsoft.com/es-es/windows/wsl/install-win10#step-4

If Docker is installed correctly, you will be able to execute `docker --version` and `wsl -l -v` commands to verify the version of these tools. 

Furthermore, if we open the `Docker Desktop` application we can verify in the lower left corner that Docker is running correctly.

<img width="960" alt="docker_installed" src="https://user-images.githubusercontent.com/32359126/118696839-fd150c00-b80e-11eb-808b-ebfad23f29e5.PNG">

### Clone Git Repository to build the image locally
Use a Windows (CR + LF) end of line, it can affect the correct `TESTAR_dev\runImage` script execution.

To avoid issues you can execute next git command before clone the docker proyect:
- `git config --global core.autocrlf input`

Now we can clone current docker repository:
- `git clone https://github.com/TESTARtool/TESTAR_dev.git -b arend_kubernetes --single-branch`

<img width="689" alt="clone_docker_repo" src="https://user-images.githubusercontent.com/32359126/118697557-b83da500-b80f-11eb-895a-db90821b9609.PNG">

### Mount directories: Windows host <-> Docker container
Docker container needs a directory reference to our Windows host, we can do this using the `--mount` options.

This will allow us to modify and customize settings protocols and to store output results from outside the Docker container.

<img width="789" alt="docker_testardock" src="https://user-images.githubusercontent.com/32359126/118700746-49624b00-b813-11eb-93b0-2d311c3a093b.png">

To do this we need to adapt our Windows host directories, or edit in the `TESTAR_dev\makeAndRunDocker.bat` file the `docker run --mount` references:

1. Create the directories `C:\testardock\settings` and `C:\testardock\output` in our Windows enviroment.

2. Modify the default reference `C:\Users\a.slomp\Source\Repos\TESTAR_dev` to our `TESTAR_dev` directory: 
Example `C:\Users\testar\Desktop\TESTAR_dev`

3. Rename docker tag name `aslomp/testar:latest` if desired (also references)

<img width="692" alt="docker_makeAndRun" src="https://user-images.githubusercontent.com/32359126/118701584-297f5700-b814-11eb-9b95-8c41c54515fb.PNG">

### Build the docker container

Open a command line inside `TESTAR_dev` and execute:

- `makeAndRunDocker.bat`

`call gradlew distTar` : This will compile TESTAR and create a testar tar distribution

`docker build -t aslomp/testar:latest .` : This will invoke the `TESTAR_dev\Dockerfile` file to build an image with the specific tag name `aslomp/testar:latest`

#### TESTAR Dockerfile content

Download the chrome docker image we need to execute TESTAT with chromedriver

`FROM selenium/standalone-chrome`

Become superuser to have permissions

`USER root`

Update the docker environment and install openjdk-14 TESTAR requirement

`RUN apt-get -o Acquire::Check-Valid-Until=false -o Acquire::Check-Date=false update && apt-get install -y openjdk-14-jdk`

Install required x11 library to interact with the X-GUI

`RUN apt-get install -y libxkbcommon-x11-0`

Add previous .tar distribution to this docker container

`ADD testar/target/distributions/testar.tar .`

Set the Java Home directory in our docker container environment

`ENV JAVA_HOME "/usr/lib/jvm/java-14-openjdk-amd64"`

Set the display in our docker container environment, to know how to communicate with the GUI

`ENV DISPLAY=":99.0"`

Copy the "TESTAR_dev\runImage" script inside the docker container, because is the one we use to launch TESTAR

`COPY runImage /runImage`

Copy "TESTAR_dev\README.Docker" informative instructions

`COPY README.Docker /README.Docker`

Add executable permissions to the runImage script

`RUN chmod 777 /runImage`

Add a command line instruction to execute runImage script. This will execute this script if the docker container it is executed without specific commands

`CMD [ "sh", "/runImage"]`

#### runImage script
Previous Dockerfile will create the docker container and `TESTAR_dev\runImage` will execute TESTAR software inside the docker container.

Declare we want to use default /bin/sh unix shell

`#!/bin/sh`

Print informative instructions in the console

`cat /README.Docker`

Start the virtual X-server enviroment, that allows TESTAR to execute GUI interaction

`echo "Start Xvfb"
/opt/bin/start-xvfb.sh &
sleep 2`

Move to TESTAR directory and execute it

`cd /testar/bin
./testar`
