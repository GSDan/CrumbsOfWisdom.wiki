# The "Moan Box"

We import the relevant libraries before defining the server address for where we want the recordings uploaded to. 

    import os
    import errno
    import requests
    import threading
    import RPi.GPIO as GPIO
    from time import sleep
    import subprocess

    rec_num = 0
    recordingsFolder = "./Recordings"
    serverAddress = "http://46.101.42.140:1337/"

As with the other boxes, we tell the Pi to make the downloads folder if it doesn't exist. We then request that it upload an audio file to the server address, before printing a response to ensure that the system is working. 
def uploadQuestion(localPath):
	   
     print "Uploading " + localPath
	        with open(localPath, 'rb') as payload:
		        files = {"recording" : payload}
		        res = requests.post(serverAddress + "Question/upload", files = files)
		
		        if res.status_code == 200:
			        print "UPLPOAD RETURN: " + str(res.json())
			        return True
		        else:
			        print "Upload failed!!"
			        return False

We call on the subprocess library to ensure that we can play instructions, record messages and process recordings.

    def play_it(mp3file):
	    com_playfile = "mpg123 %s" % mp3file
	    subprocess.call(com_playfile, shell=True)

    def record_message():
	    return subprocess.Popen(com_record, shell=True)

    def process_recording(pid):
	    pid.terminate()
	    pid.kill()
	    subprocess.call(com_kill, shell=True)
	    print "Kill Kill Kill!"
	    subprocess.call(com_lame, shell=True)
	    subprocess.call(com_move, shell=True)
	    subprocess.call(com_play, shell=True)

A while loop listens for the user to press the button, and either begins recording, or if the LED goes off when the button is pressed, it stops recording and processes the audio file. 

    while True:
		    but = GPIO.input(gBut)
		    if but != butState:
			    if but == 0:
		
				    if ledState:
					    GPIO.output(gLed, GPIO.LOW)
					    print "off"
					    process_recording(pid)
				    else:
					    GPIO.output(gLed, GPIO.HIGH)
					    print "on"
					    pid = record_message()
				    ledState = not(ledState)
		    butState = but
		    sleep(0.1)
	