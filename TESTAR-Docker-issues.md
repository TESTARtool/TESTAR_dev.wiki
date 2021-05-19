## Docker issues

#### x11 library missing

Sometimes, when the operating system image is being downloaded and installed, the x11 library that allows us to interact with the internal GUI of the Docker containers, is not installed correctly.

This issue can be fixed by including the installation of the `libxkbcommon-x11-0` library in the Dockerfile file: <br />
`RUN apt-get -o Acquire::Check-Valid-Until=false -o Acquire::Check-Date=false update && apt-get install -y openjdk-14-jdk` <br />
`RUN apt-get install -y libxkbcommon-x11-0`

#### Docker memory issue (System is offline!)

Sometimes it happens that TESTAR indicates that the website under test is offline, and that the system has crashed. <br />
We have found that most of the time this is because the Docker container has insufficient memory and the chromedriver + chrome stops working.

We recommend launching the Docker container with a memory of 512m aprox, you can modify this parameter in the file `TmakeAndRunDocker.bat` by adding the command: <br />
`docker run -d --shm-size=512m`

Depending on the complexity of the web page that we are going to test, in terms of the amount of images, videos or scripts that are included in the web and use memory, it may be necessary to increase the memory of the Docker container.