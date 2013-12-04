There are many modules to dashee, which can be installed in different location. Below list an overview of the task each module is responsible to do. To install the software please follow the link for each type of module.

The folder structure dictates a client server model, where the `server` folder holds the code that goes on the server based environments such as the Pi, and the `client` folder dictates clients which communicate to the server. 

The `client` folder is broken into subfolders which dictate the type of device they support for example `Android` holds the Java code which builds the `.apk` file for Android devices, and the `ps3` folder holds the python script designed to read from the controller and send commands to the server.

----

###The Server 
Our servers provide two environment which is split into **virtual** and **real**, The **real** environment is controlled by a linux based operating system (Usually a Pi), and the **virtual** environment used for testing is provided as a Chrome App.

#### Real Server Environment
To set up the real server environment follow the steps:

 1. [Assemble Hardware](./Assemble-Hardware) - Before you can begin controlling a host you need to ensure your hardware is set up correctly. This also includes links and guides to getting the Raspberry Pi installed with the required operating system.
 2. [Install-Server-Programs](./Install-Server-Programs) - A guide to building, testing, installing and running the server program designed to control the host.

#### Virtual Server Environment (Coming soon)
For testing we use a virtual environment which is ran on the Chrome browser.

----

### The Client environment
Coming soon

#### Android application
Coming soon

#### PS3 python application
Coming soon

#### Chrome client App
Coming soon

#### Mixing your own - The protocol
Coming soon

----

Please feel free to add to issue list if you find problems with installation, or missing guides