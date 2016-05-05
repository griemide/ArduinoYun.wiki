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

***
### ls -l
Do the following steps to install a shortcut:
* use PuTTY tool to login via ssh
* use **vi l** to create file containing one line  ``ls- l``
* use **Esc** key to change mode and type-in **:wq**
* use **chmod 755** to make the file executable


