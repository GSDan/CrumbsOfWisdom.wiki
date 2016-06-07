# The "Moan Box" 

## About
The MoanBox is the first object to interact with in the Crumbs of Wisdom system flow. It is a device designed to record an audio message and to send it to the AdviceServer. The casing is a cookie tin which is modified to be installed like wall-mounted telephone. The user interface is kept very simple: A telephone handle is used to listen to instructions and record messages. A big button on the front side of the box starts and stops the recording. As soon as a recording is started, a red LED lights up and stays on until the recording is stopped. 

## Hardware
The Moan Box comprises the following components:
* a bicuit tin for the casing of the device
* a handset in shape of a old-fashioned telephone handle
* a Raspberry Pi 3
* a micro-USB power charger
* a USB sound card for line-in and line-out
* a headset sound adapter cable
* a LED + resistor
* a big push button
* fabrication materials such as cables, bolts, nuts and acrylics for laser cutting 

Some of the components are supposed to be placed on outside of the tin box, such as for example the push button and LED. Therefore, tools for metal cutting and drilling are also needed.
In the inside, the components are kept in place by a custom tailored stackable acrylic frame. We built this frame by designing the frame parts in Adobe Illustrator and fabricating them with a laser cutter and a clear cast acrylic sheet (800x400x3mm).

In our device we connected the push button to GPIO pin 7 and the LED to pin 10. The handset telephone is connected to any of the USB slots via a USB sound card and a headset adapter cable. 

## Raspberry Pi Configuration
In order to run the moanBox.py program, the Pi needs to be configured for WiFi access and sound line-in/line-out via an external USB sound card. For replicating this project please take care of the following important setup steps:

1. **WiFi**: Get the Pi connected to WiFi, so it can connect to the AdviceServer.
2. **MP3 codec**: The `arecord` command save recordings in WAV format. However, this results in big files which would take long to upload on the server. Therefore the WAV-files need to be converted into MP3-files. To facilitate this, the LAME codec needs to be installed. This can be done on the command line by typing in:

    `sudo apt-get install lame`
3. **Sound Settings**: Sound settings on the Raspberry Pi are controlled by [adjusting the ALSA configuration files](http://alsa.opensrc.org/MultipleCards#alsa.conf_structure). The Pi has by default only an in-built line-out connection, so the Pi needs to be connected to the telephone handle by means of a USB sound card and a headset adapter. Accordingly, the ALSA settings need to be changed, so that the USB sound card becomes the new default sound channel and that this default setting is persistent for every reboot. Also make sure the volumes settings are cofigured appropriately by using the `alsamixer`. The specific settings will depend on your respective hardware, but there are several tutorials out there helping with the setup:
    * [http://computers.tutsplus.com/articles/using-a-usb-audio-device-with-a-raspberry-pi--mac-55876](http://computers.tutsplus.com/articles/using-a-usb-audio-device-with-a-raspberry-pi--mac-55876)
    * [http://mutsuda.com/2012/09/07/raspberry-pi-into-an-audio-spying-device/](http://mutsuda.com/2012/09/07/raspberry-pi-into-an-audio-spying-device/)
    * [http://www.g7smy.co.uk/2013/08/recording-sound-on-the-raspberry-pi/](http://www.g7smy.co.uk/2013/08/recording-sound-on-the-raspberry-pi/)
    * [http://blog.scphillips.com/posts/2013/01/sound-configuration-on-raspberry-pi-with-alsa/](http://blog.scphillips.com/posts/2013/01/sound-configuration-on-raspberry-pi-with-alsa/)

## Software 

Two files are needed to operate the Moan Box:
* `launch.sh` makes sure that the Moan Box program is started with every system boot.
* `moanBox.py` provides all device functionality including recordings, system feedback to the user and communication with the server.

In detail, `moanBox.py` program takes care of the following device tasks:
* It connects the MoanBox to the Advice Server and communicates with it via the `sendQuestion()` and `uploadQuestion()` functions.
* When the button is pressed, the program starts to record an audio message by sending an `arecord` bash-command. The recording is stopped when the button is pressed again and the script kills the terminal process.
* After the recording is finished, the program converts the resulting WAV-file into a high-quality MP3 (using a `lame` shell command) and moves it to a specified folder.
* A second thread running in the background checks for new files in the recordings folder, uploads them to the server and deletes them after successful upload.
