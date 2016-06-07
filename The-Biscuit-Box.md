# The Biscuit Box 

The code for the Biscuit Box is very similar to that of the Printer Box in that it imports all of the relevant libraries, including threading, before defining the server address and where to download the audio files from:

    downloadsFolder = "./QuestionFiles"
    serverAddress = "http://46.101.42.140:1337/"
    pollIntervalMinutes = 1

Much like the Printer Box, on one thread the script tells the Pi to search the server for any new audio files (and subsequently download them if there are new ones): 
    
    def RefreshQuestions():
	    while True:
		    print "POLLING SERVER"
		    res = requests.get(serverAddress + "question/getnew")

		    for question in res.json():
			    localPath = os.path.join(downloadsFolder, os.path.basename(question["id"] + ".mp3"))

Then, using the PiCamera, we define the dimensions of the image we want cropping, whilst increasing the contrast: 

     original = Image.open(tempImageFile)
	    contrast = ImageEnhance.Contrast(original)
	    original = contrast.enhance(3)
	    width, height = original.size 
	    left = int(width/3.3)
	    top = height/6
	    right = int(width - width/3.3)
	    bottom = height - height/6
	    original.crop((left, top, right, bottom)).save(tempImageFile)

Using a while loop, the Pi is told to take a photo and upload it if the camera button has been pressed. If the 'skip' button is pressed, then the last played audio message will be dismissed, and the next audio from the downloads folder will be played. 

while True:
		    camButCurrState = GPIO.input (gCamBut)
		    if camButCurrState != camButPrevState:
			    if camButCurrState == 1:

				    if canTakePhoto and not hasTakenPhoto:
					    print "Taking photo"
					    TakeAndCropPhoto()
					
					    success = UploadImage()

					    if success:
						    print "Deleting file:", lastPlayed
						    os.remove(lastPlayed)

				    else:
					    print "Can't take a photo right now"

		    skipButCurrState = GPIO.input (gSkipBut)

		    if skipButCurrState != skipButPrevState:
			    if skipButCurrState == 1:
				    print "Skip button!"

				    data = {"questionId" : lastQuestionId }
				    res = requests.post(serverAddress + "question/dismiss", data = data)
				    os.remove(lastPlayed)

				    if os.listdir(downloadsFolder):
					    PlayQuestion()

The threading module that we imported allows us to use different threads to check the server for new audio, measure the light level inside the Biscuit Box, and check the status of the 'take photo button'. The script below shows the thread that measures the light level. 

    lightLevelThread = threading.Thread(name="biscuitLight", target=CheckLightLevels)
    lightLevelThread.setDaemon(True)
    lightLevelThread.start()