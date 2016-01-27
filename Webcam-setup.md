Our sound attenuation chambers have no viewing windows, so we use a Genius Wide Angle webcam, along with VLC media player and MJPG-Streamer.

## VLC for monitoring

1. Install VLC media player. `sudo apt-get install vlc`

2. Make an executable bash script on the desktop so you can open your webcam stream by double clicking an icon on the touchscreen.

  * Find the name of your webcam device. `ls /dev/video*`

  * Make a bash script on the Desktop.
    ```
    cd Desktop
    sudo nano run_vlc.sh
    ```

  * Fill the script with this text (where `/dev/video0` directs to the name of your device):
    ```
    #!/bin/bash
    vlc v4l2:///dev/video0
    ```

  * Save.

  * Make the script executable.
    ```
    sudo chmod 755 run_vlc.sh
    ```

3. To run this script, double click on run_vlc.sh on the Desktop and select "Execute in Terminal".

## MJPG-Streamer for streaming

We stream video via the local network so the birds can be monitored on other computers on the local network.

1. Install MJPG-Streamer using these instructions (through the "Export Paths" step). [http://jacobsalmela.com/raspberry-pi-webcam-using-mjpg-streamer-over-internet/](http://jacobsalmela.com/raspberry-pi-webcam-using-mjpg-streamer-over-internet/)

2. Make MJPG-Streamer run in the background.

  * Make a bash script on the Desktop.
    ```
    sudo nano /etc/init.d/livestream.sh
    ```

  * Fill the script with this text, where <username> and <password> are the username and password you want to protect the website with:
    ```
    #!/bin/bash
    /usr/local/bin/mjpg_streamer -l "/usr/local/lib/input_uc.so -y" -o "/usr/local/lib/output_http.so -w /usr/local/www -c <username>:<password>" -b
    ```

  * Make the script executable.
    ```
    sudo chmod 755 /etc/init.d/livestream.sh
    sudo update-rc.d livestream.sh defaults
    ```

  * Reboot.