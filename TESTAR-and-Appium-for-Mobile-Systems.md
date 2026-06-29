# Local architecture

[Appium](https://appium.io/docs/en/2.0/) is an open-source test automation framework that extracts the information of mobile system elements and sends commands to interact with them. TESTAR integrates the java-client plugin of Appium in order to implement the AndroidDriver to test Android mobile systems and the IOSDriver to test iOS mobile systems. 

## Preparing a mobile emulator

Unlike Desktop and Web applications, for mobile applications, it is necessary to prepare an environment that allows us to run the desired system under test. Users can connect a real mobile device to a computer or prepare different Android or iOS virtual emulators. We recommend starting with the official [Android Studio IDE](https://developer.android.com/studio/run/emulator).

Android Studio contains the Android Virtual Device (AVD) feature, which allows specifying the Android version and hardware characteristics to launch a simulated device. Once you have configured an AVD, you will be able to run a simulated mobile on your host computer. 

<img width="958" alt="emulator_running" src="https://user-images.githubusercontent.com/32359126/234551767-5580a379-9205-43d5-9409-2be742d9e483.png">

## Installing Appium v2

You can install Appium on your computer using the **NPM** package manager. 

1. **Install NodeJS and NPM:** NodeJS is a run-time environment software that allows to execution of programs written in JavaScript. And Node Package Manager (NPM) is an application and repository for developing and sharing JavaScript projects and their code (like Appium). Since NPM is included by default in NodeJS, what you need is to [download and install NodeJS in your system](https://nodejs.org/en/download)

2. **Install Appium with npm:** Once NPM is installed in your system, you can install the Appium project by opening a command prompt and typing:  

  ```
  npm uninstall -g appium
  npm install -g appium@2.19.0
  ```

  After the installation, verify you are using some Appium version 2.X.Y by typing:  

  `appium --version`  
  
3. **Install Appium uiautomator2 driver:** Appium is already installed with NPM, but you also need to install a mobile driver to connect and interact with mobile environments. You can type the command:  

  ```
  appium driver uninstall uiautomator2
  appium driver install uiautomator2@4.2.8  
  ```

  Finally, to verify the driver installation, you can type:  

  `appium driver list --installed`  

## Running Appium

To verify Appium is installed correctly, you can launch the Appium server in a command prompt by executing:  

`appium --relaxed-security --session-override --base-path /wd/hub`  

For security reasons, Appium client sessions can not request feature enablement via capabilities. However, we use the `--relaxed-security` parameter for local testing purposes to disable this security temporarily. The command `--session-override` is used to re-run multiple test instances. Furthermore, we use the `--base-path /wd/hub` to enable the path direction on which TESTAR requests the connection with Appium.

<img width="639" alt="appium_running" src="https://user-images.githubusercontent.com/32359126/234554306-839cf439-c77a-44cf-ae26-940180fe1351.png">

**Troubleshooting** We recommend running Appium from an external Windows Command Prompt, PowerShell, or bash, rather than from IDEs like Visual Studio. Running Appium since IDEs can provoke middleware IP connection issues.

## Running TESTAR with mobile applications

The user needs to configure the file `./settings/android_generic/DesiredCapabilities.json` to indicate to TESTAR:  
* to which `deviceName` we want to connect (AVD name created).  
* the `platformName` that corresponds with the mobile platform (Android).  
* the `app` to test (local APK).  
* the `automationName` that corresponds with the Appium mobile driver (UiAutomator2).  
* the `appWaitActivity` to use a starting state to initialize the testing process.  

![image](https://github.com/TESTARtool/TESTAR_dev/assets/32359126/236faa93-1eda-4bc7-8519-385992fabd05)

Once the mobile device is ready, the Appium server initialized, and the `DesiredCapabilities.json` configured, we can launch TESTAR to SPY mobile applications or to GENERATE test sequences.  

![image](https://github.com/TESTARtool/TESTAR_dev/assets/32359126/726fca10-908a-41b1-8ed6-33dc12d33059)

<img width="959" alt="android_spy_mode" src="https://user-images.githubusercontent.com/32359126/234553981-736a915d-669d-4e3a-83c9-f44478c163dd.png">

# Docker architecture

## Deploy virtual mobile emulator and Appium

Following the [budtmo/docker-android](https://github.com/budtmo/docker-android) project, we provide a [docker-compose-android.yml](https://github.com/TESTARtool/TESTAR_dev/blob/fad351dfea5db71d0031eb3b1c3fcdf8c971a2cd/docker-compose-android.yml) file that allows to deploy and connect Docker containers to deploy a virtual mobile emulator and Appium as a remote service.

* **INFO:** Running the Android emulator requires a Linux Host with KVM enabled
* **RUN:** `docker-compose -f docker-compose-android.yml up`

You can connect to port 6080 through the browser (on which these Docker services are deployed) to check that the mobile emulator and the Appium server are running.

<img width="695" alt="docker_emulator" src="https://user-images.githubusercontent.com/32359126/234558516-46ba85de-38a3-4a91-80ae-112c8efd619f.png">

## Running TESTAR with dockerized mobile applications

In case of running the emulator and Appium inside docker containers, the user needs to configure the file `./settings/android_generic/DesiredCapabilitiesDockerEmulator.json` to indicate to TESTAR:  
* to which `deviceName` we want to connect (Docker emulator name created).  
* the `platformName` that corresponds with the mobile platform (Android).  
* the `app` to test (remote **raw** APK link that allows Appium to connect and download the application).  
* the `automationName` that corresponds with the Appium mobile driver (UiAutomator2).  
* the `appWaitActivity` to use a starting state to initialize the testing process.  
* the `isEmulatorDocker` flag to indicate TESTAR we expect a remote docker container.  
* the `ipAddressAppium` to remotely connect with the IP address of the Appium docker container.  

![image](https://github.com/TESTARtool/TESTAR_dev/assets/32359126/efbd8146-dcb6-4b9d-bcd6-01c3436e1f60)

Once the docker containers with the device emulator and Appium are running and the `DesiredCapabilitiesDockerEmulator.json` is configured, we can modify the SUT connector value and launch TESTAR SPY or GENERATE modes.

![image](https://github.com/TESTARtool/TESTAR_dev/assets/32359126/0a07fa72-54d4-4f01-8356-df4baf5e3ff6)

# Installing Android on VMware ESXi

This guide may be helpful for stakeholders that have interest in deploying an Android virtual device in virtual servers like VMware ESXi:  

https://www.nakivo.com/blog/installing-android-on-vmware-esxi-a-how-to-guide/