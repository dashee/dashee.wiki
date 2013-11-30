The dashee server is designed to use make as a building tool below highlights some of the main make targets and thier description

 * `make all`: Build objects, run tests and finally build **binaries**.
 * `make tests`: build tests, run tests
 * `make binfile`: build the binary data files required for testing
 * `make clean`: Clean all files
 * `make install`: Install the server to 

#Installing required packages before building.

Before you can build in debug mode you are required to install libcppunit-dev which provides development header files for CPPUnit. We use CPPUnit to ensure the system is a 100% before a debug version can be built. You can find out more about CPPUnit at their official site http://sourceforge.net/apps/mediawiki/cppunit/

If you are using debian you can run

    apt-get install libcppunit-dev

Other packages which the program build uses are listed below:

    doxygen tar gzip

#Building the Program

Inside your downloaded src file or svn checkout build by running:

    make

*you can use `-s` to suppress build output*

To run the program try:

    bin/servo

*For commandline options please refer to our [servod.conf](./servod.conf) page*

##Running the servoboard without the Pololu board
For testing purposes or in the case where the board is not available, the servod program can work on a binary file. To create this binary file manually you can use the following:

    make binfile

The above will generated a folder `data` and inside this folder will exist a file called `Servo.bin`.

To run the controller using the file use:

    bin/servo --servotype 2 --servo data/Servo.bin

##Running the server in the background.

To run the program in the background, try using the daemon version of the server program. A `servod` program will be built by using `make all` to start your server try

    bin/servod

*Note its better to try `bin/servo -vvvvvvv` once just to ensure all is working before continuing*

##Installing the program to your system

Before you begin note that the installation process has only been tested on the Raspberry Pi wheezy debian distribution.

To install try:

    make install

###Troubleshooting
For debugging its better to enable `verbosity` there are two ways of doing this

    bin/servo --verbosity 5
    bin/servo --vvvv

Both of the commands are equivalent to each other, Note our verbosity by default is set to 1, and any additional `-v` add to that number.

If your tests are failing, or you are struggling with compiling the program please let us know on https://github.com/dashee-bot/dashee/issues and we can have a look.
