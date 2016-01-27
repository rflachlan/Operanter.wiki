Our sound attenuation chambers have no viewing windows, so we use a Genius Wide Angle webcam, along with VLC media player and MJPG-Streamer.

## For monitoring purposes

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