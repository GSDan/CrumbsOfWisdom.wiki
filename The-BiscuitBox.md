# The BiscuitBox



The BiscuitBox is the most complex part of the CrumbsOfWisdom project, featuring several input methods, threading and networking. The embedded Raspberry Pi Zero downloads unanswered questions from the AdviceServer and plays one when the box is opened. The user may write a reply onto a supplied post-it note, place the reply onto the camera platform and close the box, before using an external button to take a photo of the note. The photo is then uploaded to the AdviceServer as a piece of advice for use by the PrinterBox. Unwanted questions can be skipped without writing advice by pressing another button.

It runs on four main threads: one checking for any unanswered questions on the server, one monitoring the light levels, one checking if buttons have been pressed and another managing logic for playing the question audio files.

The program is contained within CrumbsOfWisdom/biscuitBox/main.py. It requires the requests, subprocess and PIL libraries as well as mplayer.

### Hardware

As well as a WiFi adapter, a way of playing audio and a camera, the BiscuitBox requires this GPIO-connected hardware:

* Pin 16 = Light-controlled variable resistor inside the box (Also requires 3V3 power pin)
* Pin 15 = Button on the outside of the box for taking a photo
* Pin 22 = Skip question button inside the box
* Pin 7 = LED on the outside of the box, signalling that a new question has been downloaded

All GPIO components also require a ground connection.

### Server Thread

This thread - running the RefreshQuestions function - is very similar in function to how the PrinterBox refreshes for new images from the server. It uses the AdviceServer's question/getNew route to get a list of unanswered questions every few minutes. If it receives a question which isn't present in the local downloads cache, it downloads the file ready for playback.

### Light Levels Thread

This other thread (CheckLightLevels) monitors the amount of light available to the attached light-controlled variable resistor, positioned inside the box. By taking a sample roughly every 0.2 seconds, a rolling one second window is collected and averaged for the rest of the program to use. This short, averaged window is used to reduce unwanted noise and reading outliers. 

### Check Buttons Thread

This thread uses the function CheckButtonStatus to see if either of the two buttons have been pressed. One will skip the last asked question, another will take a photo in reply to it. The photo will only be taken if the box is shut. Once taken, the photo is cropped, edited for maximum contrast and uploaded.

### Main Thread

This thread acts as a managerial process, checking every 1.5 seconds whether the box has been opened and -- if so -- if a question has been played. If the box is closed after a question has played, it will allow a photo to be taken.


