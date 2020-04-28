# **Overview**
## Background
The proposed project is to help current Engineers quickly adapt their lab stations to be able to work from home.  Most people can remote into their lab computers from home and control the hardware, but one major issue is that many power supplies used are older and cannot be controlled remotely.  There is potential for expensive hardware to overheat, and so an engineer must come into the office/lab to turn on the hardware when they arrive and turn it off before they leave, while keeping an eye on it for most of the day.  A simple solution would be to have in inline relay between the hardware and the power supply as well as a temperature sensor that can be attached to the cpu(or other hot component) of the target hardware.  The relay can then be tripped if the temperature goes above a certain value and the hardware will be shut off.  The relay would then untrip once the temperature cools off.  This should be a cheaper and quicker solution than purchasing a new power supply that can be controlled remotely.  This design will also be unaffected by any network outages because it only relies on temperature of the hardware and controlling  a relay.  A stretch goal could be also remotely controlling the relay.

## Design
[Block Diagram](https://user-images.githubusercontent.com/55244089/78522109-3e2c9700-779a-11ea-88aa-43cc0daeea00.png)

The design will consist of 2 hardware drivers(GPIO and I2C) that control a relay and a temperature sensor respectively.
The hardware platform will be a raspberry pi 3 B+ leveraging the Buildroot build system.
The controlling application(OverTemp) will keep track of the temperature and turn the relay on/off depending on the temperature value.  

There is also a settling temperature settling temperature that tells the app when the device is safe to turn back on.

The app is started in the terminal with overtempApp "max_temp" "settling temp" [optional 'd' for daemon]'

A video of the application can be found in the following wiki page:
[Final Project Video](https://github.com/cu-ecen-5013/final-project-kbryan3/wiki/Kyle's-Final-Project-Video)

# **Future Work**
Add the ability to remotely control the relay if the user wants to(still can run completely independent of a user). This would be done via ethernet. [Ethernet Ticket](https://github.com/cu-ecen-5013/final-project-kbryan3/issues/7)



# **Target Build System**

Project will be done in Buildroot

# **Hardware Platform**

The hardware platform is a raspberry pi 3 B+, which I have procured on my own.

# **Open Source Projects Used**

Used WiringPi utility to control the I2C temp sensor and GPIO relay. 

# **Previously Discussed Content**

The previously used content will mainly be threading(a thread for the temperature sensor and a thread for the relay control), buildroot setup, writing to a file and daemon
# **New Content**
New content is writing and reading from external signals, I2C and GPIO.
# **Shared Material**
Leveraged daemon code from previous assignment

# **Source Code Organization**

Buildroot Repository will be hosted at https://github.com/cu-ecen-5013/assignment-4-buildroot-kbryan3

OverTemp Application code will be hosted in an application subfolder in repository at https://github.com/cu-ecen-5013/assignment-3-manual-kernel-and-root-filesystem-build-kbryan3
# **Schedule**
https://github.com/cu-ecen-5013/final-project-kbryan3/wiki/Schedule