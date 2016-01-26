These instructions are for setting up your audio on the Raspberry Pi to work with Operanter for playback of auditory stimulus presentation.

## Hardware

Due to inadequacies with the Raspberry Pi's audio out port, as well as problems with the USB drives, we had the most luck with an inexpensive (~£10) HDMI adapter (CAMAC HDMI to VGA with Audio Out adapter).

## Software

1. The CAMAC HDMI adapter was recognised by Operanter without further installation.

2. To force audio to play through HDMI by default:

  * ```sudo nano /boot/config.txt```
    * Set `hdmi_drive=2`.

  * Reboot.