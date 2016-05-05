Welcome to the ArduinoYun wiki!

***

## scripts for use with Arduino Yun on SD card

* telnet
* List long

### Telnet
Arduino Yun uses port 6571 on localhost for the serial port of the bridge interface

Do the following steps to install a shortcut:
*use PuTTY tool to login via ssh
*use **vi tn** to create file containing one line  ``unix telnet localhost 6571``

*use **Esc** key to change mode and type-in **:wq**
*use **chmod 755** to make the file executable
*change to **/usr/bin**
*create soft link under *by typing **ln -s /mnt/sda1/arduino/www/tn tn**

***
### ls -l
Do the following steps to install a shortcut:/
*use PuTTY tool to login via ssh
use **vi l** to create file containing one line  ``ls- l
*use **chmod 755** to make the file executable


