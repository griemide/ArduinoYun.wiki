Welcome to the ArduinoYun wiki!

***

## Tools for usage with Arduino Yun

* telnet
* ls -l

### Telnet
Arduino Yun uses port 6571 on localhost for the serial port of the bridge interface

Do the following steps to install a shortcut:
* use PuTTY tool to login via ssh
* use **vi tn** to create file containing one line  ``telnet localhost 6571``
* use **Esc** key to change mode and type-in **:wq**
* use **chmod 755** to make the file executable
* change to **/usr/bin**
* create soft link by typing **ln -s /mnt/sda1/arduino/www/tn tn**
* type **tn** to start telnet session
* type **ctrl c** and **e** to end telnet session 

***
### ls -l
Do the following steps to install a shortcut:
* use e.g. 'PuTTY' for windows or 'serverauditor' for iOS to login via ssh
* type **vi l** to create a file **l** using build-in **vi**-editor which contains the line ``ls- l``
* type **Esc** key to change input mode and 
* type **:wq** to **w**rite the file and **q**uit 
* type **chmod 755** to make the file executable


