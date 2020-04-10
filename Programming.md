# Starting from nothing - Python3
Clean Raspbian install https://www.raspberrypi.org/downloads/

config via wired ethernet, set new default password, localization and update
shell `raspi-config`, enable SSH and I2C

config screen for display with new screen params and comment out the Pi 4 section (I had it lying around)
https://learn.adafruit.com/adafruit-5-800x480-tft-hdmi-monitor-touchscreen-backpack/raspberry-pi-config
https://www.waveshare.com/wiki/5inch_HDMI_LCD

`sudo pip3 install adafruit-circuitpython-motorkit`

https://learn.adafruit.com/adafruit-dc-and-stepper-motor-hat-for-raspberry-pi/overview
start hacking with motorkit 
`python3` to run program

## make sure to release() the stepper when done, or it will get HOT.