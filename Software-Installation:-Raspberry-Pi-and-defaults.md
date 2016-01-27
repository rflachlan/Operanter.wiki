We suggest you carry out the steps below on a Raspberry Pi with a keyboard, mouse, and monitor. After these steps are complete, your Raspberry Pi will be set up to run with the Raspberry Pi touchscreen only. You will need an SD card (we use a large 32GB card, but a much smaller one will do.)

## Install Raspbian Jessie

1. On a separate computer, download Jessie from here: [https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/)

2. Unzip the downloaded file.

3. Follow the instructions for installing the operating system to the SD card located here: [https://www.raspberrypi.org/documentation/installation/installing-images/](https://www.raspberrypi.org/documentation/installation/installing-images/)

4. Insert the SD card into your Raspberry Pi.

5. The following steps should be taken if you intend to clone from this SD card. These steps partition the SD card so that your installation is smaller than the full size of the SD card. Not all SD cards are the same, and the actual size of an SD card can be as much as 4GB smaller than its nominal size. These instructions will make it simpler to clone to another SD card that is nominally, but not exactly the same size.
  * Install gparted.
    ```sudo apt-get install gparted```
  * Run gparted.
    ```sudo gparted```
  * Delete the ext4 partition using the GUI.
  * Create a new partition the size you want using the GUI. I created one that was only 25600 MB (25GB) so that it would fit onto any future 32GB SD card.
  * Close gparted.
  * Grow the file system to fill the partition. If `mmcblk0p2` is not the name of your new partition, replace it in the code with the name.
    ```sudo resize2fs /dev/mmcblk0p2```

## Change the username and password

This will protect any personal data, especially if you plan to connect to a network and want to make your computer more difficult to discover. "newuser" is your new username.

1. Create a new user with sudo powers. 
    ```sudo useradd -m newuser -G sudo```

2. Change the password of your new user. Follow the instructions after running 
    ```sudo passwd newuser```

3. Log out and in again as newuser.

4. Check whether newuser has sudo powers by testing with visudo. 
    ```sudo visudo```

5. Delete your default user. 
    ```sudo deluser -remove-home pi```


## Change the boot defaults

This will allow the Raspberry Pi to boot directly into the GUI without a password. You can skip this step, but will need a physical keyboard every time you restart the Raspberry Pi.

* Change boot defaults by following the instructions here (summarised below): [http://raspberrypi.stackexchange.com/questions/12538/boot-into-the-gui-after-changing-default-user](http://raspberrypi.stackexchange.com/questions/12538/boot-into-the-gui-after-changing-default-user)

  ```sudo nano /usr/bin/raspiconfig```
  * Search for `pi` and replace with `newuser`.

  ```sudo nano /etc/lightdm/lightdm.conf```
  * Search for `pi` and replace with `newuser`.

  ```sudo raspi-config```
  * Select `Boot from Desktop GUI, automatically logged in as 'pi' user"`. NB: This will actually boot to newuser, not pi.

## Allow newuser to sudo commands without password

This is also not necessary, but will allow you to execute the scripts (below) that open your webcam video and the Operanter software without a keyboard. This will also restore the ability to shutdown properly through the GUI.

  * Run the sudo editor. ```sudo visudo```

    * At bottom, change `pi ALL=` to `newuser ALL=`.

## Change some touchscreen defaults

1. Change the double clicking rate for the touchscreen. The default settings for the Raspberry Pi make it difficult to open executable bash scripts on the Desktop when using the touchscreen.

  * Open or create the touchscreen default file.
    ```sudo nano ~/gtkrc-2.0```

  * Add this text to the file: ```gtk-double-click-time=1000```

  * Save.

2. If your touchscreen display is upside down, invert it.

  * Open the config file.
    ```sudo nano /boot/config.txt```

  * Add or change this line: ```lcd_rotate=2```