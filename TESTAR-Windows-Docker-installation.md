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

### Customize your protocol and settings in the mounted directory

Inside the settings mounted directory we need to include the desired webdriver java protocol with their settings. Also is important to mention that we need to create a `webdriver_xxxxxx.sse` file to indicate to TESTAR that we want to use that specific protocol when it runs.

<img width="659" alt="settings_custom" src="https://user-images.githubusercontent.com/32359126/118706145-51bd8480-b819-11eb-9e93-39bbd839f47c.PNG">

In the `test.settings` file there are some important settings that we need to customize:

- `Mode = Generate` <br />
Inside Docker we only want to execute TESTAR in generate mode

- `SUTConnectorValue = "/usr/bin/chromedriver"` <br />
This is the internal Docker image directory where we can find the chromedriver tool

- `ShowVisualSettingsDialogOnStartup = false` <br />
Disable the TESTAR GUI, because will be displayed inside the container and no one will be able to interact with

- `ShowSettingsAfterTest = false` + `VisualizeSelectedAction = false` + `FlashFeedback = false` <br />
Disable more GUI options

- `ProtocolCompileDirectory = /tmp` <br />
Should be set to an internal directory of the Docker image e.g. /tmp (this is where the compiled java files are written to)

### How to build and execute the Docker container

To build the Docker container we use the `TESTAR_dev\makeAndRunDocker.bat` file, we can open command line or powershell console and execute it.

This gradle task will compile TESTAR and create a testar.tar distribution <br />
`call gradlew distTar`

This is the Docker build instruction that will invoke the `TESTAR_dev\Dockerfile` file to build an image with the specific tag name aslomp/testar:latest 

`docker build -t aslomp/testar:latest .`

Finally, after the `Dockerfile` execution, we will run a Docker container using the mounted directories

`docker run -d --mount type=bind,source="c:\testardock\output",target=/testar/bin/output --mount type=bind,source="C:\testardock\settings",target=/testar/bin/settings --mount type=bind,source="C:\Users\testar\Desktop\TESTAR_dev",target=/mnt aslomp/testar:latest`

<img width="748" alt="launch_makeandrun" src="https://user-images.githubusercontent.com/32359126/118704723-ba0b6680-b817-11eb-8855-79a61c7347cf.PNG">

<img width="961" alt="after_build" src="https://user-images.githubusercontent.com/32359126/118704835-d14a5400-b817-11eb-8b38-641dbdf7db40.png">

#### Overview of TESTAR Dockerfile

Download the chrome docker image we need to execute TESTAT with chromedriver <br />
`FROM selenium/standalone-chrome`

Become superuser to have permissions <br />
`USER root`

Update the docker environment and install openjdk-14 TESTAR requirement <br />
`RUN apt-get -o Acquire::Check-Valid-Until=false -o Acquire::Check-Date=false update && apt-get install -y openjdk-14-jdk`

Install required x11 library to interact with the X-GUI <br />
`RUN apt-get install -y libxkbcommon-x11-0`

Add previous .tar distribution to this docker container <br />
`ADD testar/target/distributions/testar.tar .`

Set the Java Home directory in our docker container environment <br />
`ENV JAVA_HOME "/usr/lib/jvm/java-14-openjdk-amd64"`

Set the display in our docker container environment, to know how to communicate with the GUI <br />
`ENV DISPLAY=":99.0"`

Copy the "TESTAR_dev\runImage" script inside the docker container, because is the one we use to launch TESTAR <br />
`COPY runImage /runImage`

Copy "TESTAR_dev\README.Docker" informative instructions <br />
`COPY README.Docker /README.Docker`

Add executable permissions to the runImage script <br />
`RUN chmod 777 /runImage`

Add a command line instruction to execute runImage script. This will execute this script if the docker container it is executed without specific commands <br />
`CMD [ "sh", "/runImage"]`

#### Overview of runImage script
Previous Dockerfile will create the docker container and `TESTAR_dev\runImage` will execute TESTAR software inside the docker container.

Declare we want to use default /bin/sh unix shell <br />
`#!/bin/sh`

Print informative instructions in the console <br />
`cat /README.Docker`

Start the virtual X-server enviroment, that allows TESTAR to execute GUI interaction <br />
`echo "Start Xvfb"
/opt/bin/start-xvfb.sh &
sleep 2`

Move to TESTAR directory and execute it <br />
`cd /testar/bin
./testar`

## Docker issues

#### x11 library missing

Sometimes, when the operating system image is being downloaded and installed, the x11 library that allows us to interact with the internal GUI of the Docker containers, is not installed correctly.

This issue can be fixed by including the installation of the `libxkbcommon-x11-0` library in the Dockerfile file: <br />
`RUN apt-get -o Acquire::Check-Valid-Until=false -o Acquire::Check-Date=false update && apt-get install -y openjdk-14-jdk`
`RUN apt-get install -y libxkbcommon-x11-0`

#### Docker memory issue (System is offline!)

Sometimes it happens that TESTAR indicates that the website under test is offline, and that the system has crashed. <br />
We have found that most of the time this is because the Docker container has insufficient memory and the chromedriver + chrome stops working.

We recommend launching the Docker container with a memory of 512m aprox, you can modify this parameter in the file `TmakeAndRunDocker.bat` by adding the command: <br />
`docker run -d --shm-size=512m`

Depending on the complexity of the web page that we are going to test, in terms of the amount of images, videos or scripts that are included in the web and use memory, it may be necessary to increase the memory of the Docker container.