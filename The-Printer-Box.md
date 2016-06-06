# The Printer Box 

## Raspberry Pi Software 

The software on the raspberry pi searches for any new 'advice files', or images, sent to the server and downloads them and saves them. It also enables the printer to print out saved images from the downloads folder when a button is pressed. 

The Python script calls on the threading library to allow the RPi to check for new image files on the server every 60 seconds. It also checkhread and prints an image when the button is pressed. 

    import threading
    import subprocess
    import RPi.GPIO as GPIO 
    from time import sleep 

The code that defines where the RPi retrieves the image files from (the server), and saves them to (the downloads folder) is only two lines of code: 

    downloadsFolder = "./AdviceFiles"
    serverAddress = "http://46.101.42.140:1337/"

Then, within the while loop, the image file is retrieved from the Advice Server, and saved. The file is downloaded if it doesn't exist locally. A response ("DOWNLOADING") is printed to ensure that the system is working. 

    while True:
           result = requests.get(serverAddress + "advice")

            for advice in result.json():
                localPath = os.path.join(downloadsFolder, os.path.basename(advice["filename"]))

                #Download the file if it doesn't exist locally
                if not os.path.isfile(localPath):
                    params = {"fd" : advice["filename"]}
                    r = requests.get(serverAddress + "file/download", params=params, stream=True)

                    print "DOWNLOADING:", advice["filename"]

If this image has already been downloaded then, this response will be printed: 

    else:

                print "ALREADY CACHED", localPath

The code below checks the server on a separate thread and then initialises the GPIO, pins and states of the button. When the button on the top of the Printer Box is pressed, and the state is 1, it will send a response that it is printing an image. 

    try:

            # Check the server on a separate thread
	    serverPollThread = threading.Thread(name="AdviceServer", target=RefreshAdvice)
	    serverPollThread.setDaemon(True)
	    serverPollThread.start()
	
            #initialising GPIO + pins + states
            GPIO.setmode (GPIO.BOARD)
            GPIO.setup (gBut, GPIO.IN, GPIO.PUD_UP)
            butState = 1
        
            while True:
                    but = GPIO.input (gBut)
                    if but != butState:
                            if but == 1:                            
                                    print "printing image"

Using the subprocess library a Pipsta-supplied script is called which prints out a random image from the downloads folder using the Pipsta printer. If there is no image to print, it will send a response saying so. 

        if os.listdir(downloadsFolder):
                                        thisAdvice = random.choice(os.listdir(downloadsFolder))
                                        localPath = os.path.join(downloadsFolder, thisAdvice)
			
                                        subprocess.call(["python", "pipsta.py", localPath])

                                    else:
                                        print "No images to print"