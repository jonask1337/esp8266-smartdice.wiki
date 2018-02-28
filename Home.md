# Content
1. [Introduction](#introduction)
    - [Project goal](#project-goal)
    - [Project requirements](#project-requirements)
1. [Architecture](#architecture)
1. [Hardware](#hardware)
    - [Microcontroller](#microcontroller)
    - [Sensor](#sensor)
    - [Power supply](#power-supply)
    - [Case](#case)
1. [Firmware](#firmware)
1. [Web application](#web-application)
    - [Models](#models)
    - [Views](#views)
    - [Communication](#communication)
    - [Websockets](#websockets)
    - [Security](#security)
1. [Conclusion](#conclusion)

# Introduction
This is the documentation of the SmartDice project by Benedikt Ringlein and Jonas Knorr for the WS17/18 IoT course at the Hochschule RheinMain. <br />
At first the idea of the project and the requirements arising from the defined goals will be specified. When the architecture of the IoT application is shown followed by a description of the components used for building the IoT device.
The next point elaborates the firmware of the SmartDice device and in the last chapter it will be explained how the web application is working.

## Project goal
Many tabletop games and especially pen-and-paper role playing games require multiple dices with varying number of sides. Nowadays most of these games can also be played via the internet with multiple players. In this case you will often end up just using an application that generates the roll result for you. 
But with this the actual physical experience of the dice throw gets lost and with it one of the main components that makes these kinds of games so enjoyable.

So, the goal of this project was to concept and create a physical dice that can recognize a throw and display the result in a web application. The web application is accessible by all players so that everyone can see the result of the dice throw. The smartdice should also have multiple modes which represent the different dice variants and can be changed in the web application or directly at the smartdice itself. 

## Project requirements
One of the main aspects of an IoT device is the connectivity. The smartdice must communicate with the web application and therefore must feature a wireless communication technology. Also required is at least one sensor so that by analyzing its acquired data a throw can be detected. For the analysis of the data a microcontroller is needed that can read the sensor values process them and send them to the web application. The microcontroller should also offer other I/O interfaces so that it is possible to change and display the dice modes directly at the smartdice.
To be able to throw the smartdice properly it not only has to be powered by a portable power source. Also, all these components must fit into a case that is sturdy enough to survive the impact after the throws and light and small enough that it can be thrown easily.

# Architecture
The overall architecture of this project consists mainly of two parts: the SmartDice device and a web application.
The SmartDice and web application communicate via an mqtt message broker.

Since the SmartDice needs to be connected to the internet via WiFi, a hotspot can be opened on the device to connect a computer or smartphone to it for WiFi configuration.
The webapp is hosted on [Heroku](https://www.heroku.com/) and is also connected to the message broker and has access to a database that contains all the information about current sessions.

This figure visualizes the rough architecture, that will be explained in more detail in following sections.
![architecture](https://user-images.githubusercontent.com/4355340/35438287-3813466e-0296-11e8-8e17-e20dcda119f8.png)
# Hardware
The foundation for the device is a [Wemos D1 Mini](https://wiki.wemos.cc/products:d1:d1_mini) with the ESP8266 microcontroller. A battery shield for managing battery charging and discharging, as well as a motion sensor are added. A cardboard case is used to protect the hardware while in use.
Three LEDs and small resistors and a tactile button are soldered onto a strip board for device IO.
With the button the user can either start the configuration mode by pressing it for a longer period of time or switch 
to another mode with a short button press. With the three LEDs it is possible to have up to 8 different modes which would be sufficient for the smartdice to represent the most popular dice types and one or two game modes.<br />
![hardware](https://user-images.githubusercontent.com/4355340/35439932-5f670730-029d-11e8-83fc-3103393de37c.png)
## Microcontroller
The most important requirement is the ability to communicate with web application via a wireless communication technology. The ESP8266 already has a WiFi module which allows it to connect via WiFi to a network. The ESP866 also has enough resources to run a small webserver so that by opening a hotspot the user can connect to the microcontroller and can for example use the webserver to configure the device.<br />
With 11 digital I/O pins and 1 analog pin the ESP8266 also provides enough pins to connect the required LEDs and the button.

## Sensor
As sensor the GY-521 breakout board with a [MPU-6050](https://www.invensense.com/products/motion-tracking/6-axis/mpu-6050/) device is used.
The board has a 3-axis accelerometer as well as a 3-axis gyroscope and can communicate with the ESP8266 using the I2C-Bus. The accelerometer measures the static and dynamic acceleration forces on each of its axis. For that reason, it should be able to not only detect motions of the smartdice but also the impact when hitting the ground during a throw.<br />
The additional gyroscope, which can determine the orientation of an object as well as the roll and pitch, offers the possibility to improve the detection mechanism by using it combined with the accelerometer. 
Beside the advantage of having both a gyroscope and an accelerometer, also the small size and low price were the deceiving factors to choose the GY-521 board in this project.

## Power supply
The [Battery Shield](https://wiki.wemos.cc/products:d1_mini_shields:battery_shield) for the WEMOS D1 Mini allows it to power the WEMOS D1 Mini with a lithium-ion polymer battery.
The lithium-ion polymer battery can be connected via a JST PH2-2.0MM connector with a voltage in a range between 3.3V - 4.2V.
The battery is charged via a micro usb cable with a maximum voltage of 10V. To indicate the battery level while charging, the battery shield has a green and a red led. A 100k ohm resistor was soldered from the the battery shield to the AO pin because the maximum input of the analog pin is only 3.2V. With this the voltage of the battery can be read and a estimation of the battery level determined.

The lithium-ion polymer battery used for this project has a maximum voltage of 4.2V and a capacity of 350mAh.
If fully charged the battery lasts for around 2-3 hours. For our purposes this is good enough but it would be also possible to use a battery with a larger capacity with a insignificant increase in size.

## Case
For the first protoype of the case a custom carcboard box was created.
The advantage of using a carboard box is that it can be easily and fast adjusted to your needs.
It is also pretty lightweight and cheap but still sturdy enough and able to dampen the impact. To offer additional protection from collisions pieces of rubber foam are placed in the interior of the case.
It might not as aesthetically pleasing as a 3D printed case but for prototyping it is well suited.<br />


Below the circuit diagram for the smartdice can be seen as well as a picture of the final components without the case.
![hardware plan](https://user-images.githubusercontent.com/4355340/35440998-1a349da8-02a2-11e8-85fc-5e9929509fcc.png)
![final components](https://user-images.githubusercontent.com/6740386/36805371-888b8318-1cbd-11e8-9bae-be43948b4cd8.jpg)

# Firmware
The dice firmware is written in [Arduino C](https://www.arduino.cc/reference/en/) and handles recognizing movement, communication with the web app and wifi configuration. It also manages the LEDs and the hardware button on the SmartDice.
Due to its large community many Arduino libraries, both for the ESP8266 and the MPU6050 sensor platform, are available.

In this project the [PubSubclient](https://pubsubclient.knolleary.net/) by Nick O'Leary, the [WifiManager](https://github.com/tzapu/WiFiManager) by tzapu, the MPU6050 and I2Cdev libraries from the [i2cdevlib collection](https://github.com/jrowberg/i2cdevlib) by Jeff Rowberg and some ESP8266 standard libraries from the [ESP8266 core arduino project](https://github.com/esp8266/Arduino) are used.

The main components of an Arduino program are the `setup()` and the `loop()` function. The `setup()` function will run once at the start is used mainly for initialization purposes. After that the statements included in the `loop()` function will be called continuously.

In the firmware for the smartdice at first the SDA and SCL pins where the MPU6050 sensor is connected to the ESP8266 must be set to be able to communicate over the I2C-Bus. For this the Wire and Fastwire libraries from the ESP8266 core project are used.<br />
After that the pin modes for the LEDs, the button and the analog pin will be set using the `pinMode()` function. It is also necessary to initialize the MPU6050. This is done by calling the `initialize()` function from the MPU6050 library which is included in the i2cdevlib collection. Also the motion detection is enabled and the threshold and duration parameters for the motion detection are set using the `setMotionDetectionThreshold()` and `setMotionDetectionDuration()` function which are as well from the MPU6050 library.<br />
Then the `update_led()` function will be executed which will either turn on or turn off each LED corresponding to the currently selected mode. At last the `connect_update_subscribe()` function will be called. In this function the MQTT client from the PubSubClient library tries to connect to the MQTT Broker and if it succeeds subscribes to the smartdice/<dice_id>/getmode topic.

The Process of a cycle of the loop() function is roughly shown in the activity diagram below and will be further explained in the following text section.<br />
![flowchart](https://user-images.githubusercontent.com/6740386/36776191-2cb1ec9c-1c65-11e8-9c12-4bda3896d95d.png)

The main tasks in the `loop()` function are to recognize a short and long button press and to detect if the dice thrown. If the button on the dice is pressed for a longer period the configuration mode should be started and if it is just pressed for a short time the dice mode should be changed.<br />
But at first the `loop()` function from the PubSubClient library will be executed if the MQTT client is connected to the MQTT broker. Otherwise incoming messages from subscribed topics would not be processed.
Now it will be checked if the button is pressed. For that the button state will be read in from the corresponding pin. To differ between the long and the short button press the `press_cycle_count` variable will be incremented if the button is pressed in the current cycle and set to 0 if it is not pressed.  If during a cycle of the main loop the button is pressed and the `press_cycle_count` exceeds a certain threshold, meaning that in the preceding cycles the button was also pressed, the configuration mode will be started.<br />

While in config mode the LEDs will blink continuously. This is achieved by setting a callback function for the WiFiManager which will be called before the device enters the config mode. In the callback function a ticker will be created which will toggle all LEDs in an 0.2 second interval. As next the `startConfigPortal()` function from the WiFiManager library will be executed. The function will setup the access point and starts with webserver with the configuration portal. Now the user can connect to the access point and configure the WiFi settings for the smartdice.

On the other hand, if the button is currently not pressed but was pressed in the previous cycle and therefore the `press_cycle_count` is larger than 1 but also smaller than the threshold to enter the configuration mode it must be a short button press. In this case either the mode will be changed and the new mode name will be published to the _smartdice/<dice_id>/setmode_ topic of the MQTT Broker or if the MQTT Client is currently not connected the LEDs will blink once and the MQTT client tries to reconnect to the Broker. After the mode was changed the battery level will be also updated by reading the battery voltage from the analog pin and mapping the voltage value to a number between 0 and 100 depending on the value measured when the battery was fully charged, and the value measured when the battery was empty. After that the mapped number representing the level of the battery will be send to the _smartdice/<dice_id>/battery_ topic. <br />

Every time the button wasn’t pressed in the current nor in the previous cycle it will be checked if the dice was thrown. This is done by calling the `detect_throw` function. In there it will be checked if a throw event occurred by using the `getMotionStatus()` function from the MPU650 library and by checking the `motionless_count` and `motion_count` variables. Each time no motion is recognized by the `getMotionStatus()` function the `motionless_count` will be incremented until a motion was detected. After that the variable will be set to zero. If a motion was detected the `motion_count` will be incremented.
The idea here is that when the dice is thrown a lot of motions will be detected and the `motion_count` will increase. But this would also happen by just moving the dice around in your hand. That’s why the `motionless_count` will be also checked because after a throw the dice should stand still and the `motionless_count` will get higher again, contrary to that if the dice is held in the hand the dice would never be completely motionless for a longer time. 
After a throw event was detected a message will be send to the _smartdice/<dice_id>/roll_ topic.
This message will only signal the web application that the dice was thrown, and a result should be generated. The content of the message doesn’t really matter.

# Web application
The web applications main goals are **displaying dice roll results** and **enabling interaction with the dice**, like setting the roll mode. It is written in Python using the [Django](https://www.djangoproject.com/) framework and its source code can be found [here](https://github.com/visualJ/smartdice).

Users can open game sessions, add SmartDice devices and participants and when a registered dice is rolled, the result is displayed in the session screen. Dice modes and the battery status are also displayed and the mode can be set via the interface. 

The client automatically refreshes the page, when needed.

## Models
The django built-in ORM is used for persisting objects. Four models are defined:

- **GameSession**: *SessionUser* active_user
- **SessionUser**: *str* name, *GameSession* session
- **RollResult**: *DateTime* time, *str* mode, *str* value, *SessionUser* user, *GameSession* session
- **SmartDice**: *int* dice_number, *GameSession* session, *str* mode, *int* battery

Everything is connected to the session. That is why the first step in using the application is to either create or join a session. The relevant users, results and devices can then be easily retrieved.

All the information present in an active game session is in the database. That means, at any time someone can join the session and get all information from the session, including all previous roll results.

All information about the session is removed, when a session is deleted by the users.

## Views
Method based views are used. These views are available:

| url                                  | description |
|--------------------------------------|---|
| /                                    | Display main page with options to create or join a session |
| /session/newsession                  | Create and join a new session |
| /session/<session_id>                | Display a session (sessionid  is also accepted as POST parameter) |
| /session/<session_id>/endsession     | Exit and remove a session |
| /session/<session_id>/adduser        | Add a new user to a session. POST params: username |
| /session/<session_id>/removeuser/<user_id>     | Remove a user from the session (also removed their rolls) |
| /session/<session_id>/activateuser/<user_id>   | Make a user the 'active' user |
| /session/<session_id>/adddice        | Add a smartdice to the session. POST params: dice_number |
| /session/<session_id>/removedice/<dice_id>     | Remove a smartdice from the session |
| /session/<session_id>/selectdicemode/<dice_id> | Change a smartdices mode |

## Communication
Communication with the smartdice devices happens trough a mqtt broker. [Eclipse paho](https://www.eclipse.org/paho/clients/python/) is used as a mqtt client. The following topic structure is used:

| topic | description |
|---|---|
| smartdice/<dice_number>/roll | The smartdice publishes an (empty) event, when a roll should be executed |
| smartdice/<dice_number>/setmode| A smartdice pushes mode changes to the application (so it can change its behavior) |
| smartdice/<dice_number>/getmode | The application pushes mode changes to a smartdice (so it can adjust the LEDs) |
| smartdice/<dice_number>/battery | The smartdice can push its battery status to the webapp |

The two mode topics enable the mode to be set either on the device with a physical button or in the webapp. The hierarchical topic structure enables the webapp to easily listen to all smartdicerelated events and selectively listen to events from one device or all events of a certain type.

## Websockets
Clients refresh automatically, when a change is made to a session (e.g. a user was added or a dice roll was made). To do so, each client is connected to the backend with a websocket. This websocket is used to send an update event to the clients which reload the page. Like this, the page always stays up to date without the need of constant polling. Note that this could be further improved by only loading changes in the client, instead of the whole page. [Django channels](https://channels.readthedocs.io/en/latest/) is used for the websocket functionality.

## Security
The security needs of this application are rather low. The dice rolls are executed by the webapplication and can not be manipulated in any meaningful way. The application is intended to only be used for games. It is expected that no sensitive or personal data will be used. The risk of attacks is very low, since there is not much to gain when the application is used in its intended usecase.

# Conclusion
We designed a device, firmware and a web application that can enrich die playing experience of board games and showed with a working prototype, that our technology selection is feasible.
In the development process, different problems and approaches to building IoT devices were explored.

However, there are still some improvements that could be done. 
The web application could be extended to provide a REST API, so that third party app could use the existing data and infrastructure for extending the dice or game experience.
Also, more dice roll modes, like randomly ordering users, could be added.
The dice movements detection could also use some tweaking and might be improved by using the gyroscope of the motion sensor.