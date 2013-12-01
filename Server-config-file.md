The remote and the server come with many configuration option to finetune your 
project. This documentation list configuration options for the server programs
and the remotes.

The configurations can be loaded for server programs by using the `--config` 
parameter. For example:

    bin/servod --config /etc/dashee/servod.conf

An example of all possible values can be found at https://github.com/dashee-bot/dashee/blob/master/server/files/examples/servod.conf.

##Command line options
 * `port <number>` - The port number.
 * `verbosity <number>` - The verbosity value.
 * `timeout <number>` - Number of seconds to timeout by.
 * `timeoutM <number>` - Number of miliseconds to timeout by.
 * `servo <filepath>` - The servo file path
 * `servotype [1|2|3]` - The servo type to run
 * `channel01-target-default <number>` - Set the default value of the channel 
when it is loaded, usefull for when you want to kill acceleration on startup.
 * `channel01-target-fallback <number>` - Set the channel fallback value.
 * `channel01-target-fallbackEnabled <number>` - Enable the fallback for the 
given channel.

##Config file
The config file can take key value pairs represented in the format of `key='value'`. The value can be of string represented by quotes or a number without any quotes. Certain values are strong typed. For example passing a string to `timeout='not valid'` will not start the program. Values such as `key=my non quoted value` can be used, but it is recommended to use quotes for strings and no quotes for numeric type values.

###General config keys
Some general settings which represent the state of the server are defined here.

    timeout=0
    timeoutM=500

 * **timeout** - Number of seconds to wait for input before falling back to non-input functions such as autonomous functions or cut power. This is helpful for cars loosing control.
 * **timeoutM** - Same as timeout but represents the number in milliseconds. A combination of timeout and timeoutM may be used to represent fractional seconds. For example 1.5, 0.5, 1.999 or 0.100

---

###server-
The server sits and listens on 2047 over UDP by default. This can be changed given the following options.

    server-port=2047
    server-protocol='UDP'

 * **server-port** - Allows to change the port the server is ran on, default is set to 2047
 * **server-protocol** - The type of server, UDP or TCP. By default we use UDP which is recommended but if you wish this can be changed.

---

###servo-
These sets of options are used to provide configuration interface to Servo controllers. One may employ many types of servo controller from different manufacturer. These options allow you to tweak your set up accordingly.

*Using a servo controller that is not defined, Read our documentation about [Hardware > Servo Controller](./wiki/Servo-Controllers). You can help us add one feel free to fork.*

    servo-type=3
    server-name='./data/Servo.bin'
    servo-channel=6

 * **servo-type** - The number represents the type of devices which controls the servo, The only board we support this program supports at the moment is the Pololu Servo board, which can be connected over UART or USB. In addition for testing we support a Dummy board, which is represented by a file on the server. The following values represent the valid servo types:
    - 1: UART
    - 2: USB
    - 3: Dummy
 * **servo-name** - Is used for representing the file-path where the device lies. For UART this is usually `/dev/ttyAMA0`, for USB `/dev/ttyUSB0` and for Dummy the file `./data/Servo.bin` is created by the makefile. Note the dummy file is a relative path to the server folder in the source-code. The default value is set to `/dev/ttyAMA0`
 * **servo-channel**-  This variable represents the number of channels a servo board represents. In some cases (like the Pololu Servo controller board) you can have different set of channels that our servod program can talk to. In these cases it is easier to add a value that will represent the number of channels that are available to communicate with. The program does not guarantee correct behaviour if an invalid channel number is accessed. For the Dummy type, the channel's must be 6 as the file only generates 6 channel dummy file.

---

###vehicle-
These sets of options are used to represent the state of the Vehicle on boot up. The following options are valid for all vehicle types.

    vehicle-pitch=128
    vehicle-roll=128
    vehicle-yaw=128
    vehicle-throttle=0
    vehicle-pitch-fallback=128
    vehicle-roll-fallback=128
    vehicle-yaw-fallback=128
    vehicle-throttle-fallback=128

 * **vehicle-type** - A string value which represent the type of vehicle the program represent, Currently we only support Car and MultiRotoarQuadX. More will be added soon. The value is defaulted to Car and is represented by a string.
 * **vehicle-pitch**, **vehicle-roll**, **vehicle-yaw** and **vehicle-throttle** - Sets the default values of each control. The default set by the system is 0
 * **vehicle-pitch-fallback**, **vehicle-roll-fallback** and **vehicle-yaw-fallback**, **vehicle-throttle-fallback** - These values are used by the server to set the system values in a given fallback mode. Example server stopped receiving communication.

---

###vehicle-car-
The following options are only valid if the `vehicle-type` is set to `Car`.

    vehicle-car-yaw-motor=0
    vehicle-car-throttle-motor=1

 * **vehicle-car-yaw-motor** - The yaw represents the Steering in a car, and so the channel which represents the servo which controls the car can be represented here. The default is set to 0.
 * **vehicle-car-throttle-motor** - The channel at which the motor sits on can be configured using this value. The default is set to 1.

---

###vehicle-multirotor-quad-
Each quad copter type `X`, `H` or `+` has 4 motors `m1`, `m2`, `m3` and `m4`. The channel which the servo board represents each of these can be changed by using the following

    vehicle-multirotor-quad-m1=0
    vehicle-multirotor-quad-m2=1
    vehicle-multirotor-quad-m3=2
    vehicle-multirotor-quad-m4=3

 * **vehicle-multirotor-quad-m1**, **vehicle-multirotor-quad-m2**, **vehicle-multirotor-quad-m3** or **vehicle-multirotor-quad-m4** - The value represent the channel each motor represents. Default is set to start from 0 for `m1` and go to 3 for `m4`.



----

##Other notes
We support communication with the servo's using the Pololu Servo controller boards. Further documentation on  these boards can be found at http://www.pololu.com/docs/0J40/all