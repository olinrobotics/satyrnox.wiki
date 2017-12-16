10-25-2017

For now, I've decided to ditch the code that I initially found on the internet for facial recognition. Instead, I am going to use the tutorial I've found here ->https://realpython.com/blog/python/face-recognition-with-python/ to get some understanding of how opencv works. I've also begun working in atom instead of a text editor.

Also, this seems important for how to get opencv working -> https://docs.opencv.org/2.4/doc/tutorials/introduction/linux_install/linux_install.html

-Ever

10-27-2017

I read through the tutorial for using opencv for facial recognition. I feel like I sort of understand how the code works. The next step is to stumble my way through trying to implement this code with a webcam. I will likely be asking Sophia or Prava for help getting this to work correctly. I've also been able to get opencv working with python on my computer.

-Ever

10-28-2017

I tested the code I had for facial recognition on some photos and it worked! I went on to a tutorial that details how to implement similar code using a webcam as the input. --> https://realpython.com/blog/python/face-detection-in-python-using-a-webcam/ That also worked! This code can detect faces using my computer's webcam, although it is currently returning some false positives. The next steps are to figure out smile detection, and get the code to return less false positives.

-Ever

11-01-2017

I am playing around with the "scalefactor" and other values that are arbitrarily set in the code. The scale factor supposedly corresponds to how far away faces are. This value is meant to compensate for this. I noticed that a low scale factor made it easy for the program to detect my face at both close and long range, while a high scale factor makes it so that my face is detected only at long range (This doesn't extend the range though). The draw backs to a low scale factor are that it makes the program detect non face things as faces, and if it's too low the program begins to lag.

"minNeighbors" seems to work similarly. It corresponds to how many objects the program can identify in one clump before it declares that a face is found. A low value seems to make the program more vulnerable to false positives (seeing faces that aren't there) and a high value seems to make the program a lot more rigid in classifying something as a face.

"minSize" seems to make it so that the program detects more false positives with a lower value and it detects false negatives with a higher value. No faces are seen if the value is too high. It's supposed to give the size of each window around the face detected.

Advice from Rocko: Keep in mind that a face does not all of a sudden not become a face. The program should recognize this and wait after it detects a face to determine if it's actually a face. Have a latency time. Also remember that if you want it to play peekaboo, you don't have to worry about far away faces. Make it have a threshold for how big or small a face should be.

My next steps should be to get some help intuitively understanding what the program is doing with the values I'm giving it and trying to optimize these values for my webcam. Then I might figure out how to implement a latency time.

-Ever

11-04-2017

I found useful links about the tuning parameters:

* [Recommended values for OpenCV detectMultiScale() parameters](https://stackoverflow.com/questions/20801015/recommended-values-for-opencv-detectmultiscale-parameters)

* [minNeighbors](https://stackoverflow.com/questions/22249579/opencv-detectmultiscale-minneighbors-parameter)

-Khang

11-07-2017

I went through the links posted with Prava and found out how the parameters work. scaleFactor makes the input smaller by a a set percentage. Since the facial recognition program only works on a set size of faces, this makes big faces small enough to be detectable by the program. minNeighbors determines how many iterations the program goes through to decide whether or not what it thought was a face originally is actually a face. If it goes through too few iterations, it will come up with many false positives, by if it goes through too many, it will come up with false negatives. The program has a certain size range for identifying faces. minSize is the smallest size it can identify as a face and maxSize is the largest size it can identify as a face.

-Ever

11-11-2017

I found out that something really important in the code is "anterior." This variable equals how many faces the program currently sees. For example, if the program sees one face, anterior will be equal to one. I've now used this to make it so that when the program changes anterior, it checks if anterior is more than zero. If it is, the program will print "Peekaboo!." The next step is to play around with the suggestion Rocko made involving a lag time for deciding that a recognized face is indeed a face.

-Ever

11-15-2017

I have now git pushed the code from my laptop onto the satyrnox github repository. It should now be easily accessible for anyone who wants to download/modify it. Reminder for those who want to update it: Open the terminal, cd your way into the folder where you have your version saved. 
Type "git add --all". 
Then type "git commit -m "[insert message detailing what you changed here]".
Last, type "git push origin Facial_Recognition-Ever"
This will update the code on github to match what you've changed.

Also, for communication between the python code and the arduino controls (to flail the arms around for Peekaboo) we will be using pyserial. To get pyserial, follow the instructions on this website: https://www.digitalocean.com/community/tutorials/how-to-install-python-3-and-set-up-a-local-programming-environment-on-ubuntu-16-04 until you get to "pip3 install package_name." Type "pip3 install pyserial" and you're done. You have now installed pyserial :)

-Ever

11/17/2017

I have found out to develop code for the arduino, you need Arduino IDE. This is pretty easy to get your hands on, just follow the instructions here (assuming you are on a Linux operating system, like Ubuntu): https://www.arduino.cc/en/Guide/Linux#toc2. There's some information here on how to use pyserial to send information from the python program to the arduino: https://playground.arduino.cc/Interfacing/Python. The plan from here is to send a command from the python program to the arduino when the program has found a new face/ when peekaboo has been achieved.

-Ever

11/29/2017

Today I worked on setting up the Arduino so that it would respond to commands from python code. I downloaded Arduino IDE from Ever's previous entry- make sure to download the 64bit file! I then tried running a basic example code file, Blink, but it wasn't working because I needed to change the permission of the port. To do this, first I went to Tools>Port and found out the port that the Arduino was connected to (mine was /dev/ttyACM0). Next, I opened the command line and typed:
sudo chmod a+rw /dev/ttyACM0
This allowed me to run code on Arduino.
Now, in order to learn how to run Arduino from python code, I have been trying to run this file from github,(https://gist.github.com/jreisstudio/4507236) ,that is the same as the Blink code, except it runs from a python code. Also, I learned that I can run this code from the command line by going to the folder that the file is in and typing:
python ./(pythoncodename).py

-Alli

12/2/2017 

I used  some of the information that Alli posted before to get the Arduino running the basic "blink" code. Make sure to type "sudo chmod a+rw /dev/ttyACM0" into the terminal! I was having trouble uploading code before I typed that in.  I found some very promising tutorials on YouTube that show first how to send commands to the arduino, and then how to send them using pyserial. The links are down below.

1. https://www.youtube.com/watch?annotation_id=annotation_267513919&feature=iv&src_vid=nG3s9Ya0btg&v=ts81ZTdY_DQ This is part 1 of a two part tutorial. This tutorial shows you how to write a program that you can run to be able to light up or turn off an LED when you send the command from your computer.

2. https://www.youtube.com/watch?v=nG3s9Ya0btg This is part 2 of the tutorial. I think it should show how to write code in python that will communicate with the arduino. 

The code I wrote from the first tutorial is here -> https://github.com/EverardoG/Webcam-Face-Detect/blob/master/blink_with_comands.ino. Run it using Arduino IDE and click on the button in the top right that looks like a magnifying glass. This is called the serial monitor. When you open it, make sure that you set the dropdown menu to "Newline" instead of "No line ending". Type "c1" and hit enter to turn on the built in LED on the arduino and type "c0" to turn it off.

Our next steps should be to run through that second tutorial and get the on board LED to light up as a place holder for the robot playing peekaboo. Then we just need the code for the robot to wave its arms around.

-Ever

12-8-2017

We have pyserial communication! The tutorials I posted before were useful for getting some understanding of how pyserial works but we weren't able to implement its code. It used commands that were only executable in Windows and we are programming in Linux (Ubuntu). "getch" and "kbhit" were the exclusive commands.

However, this video ->https://www.youtube.com/watch?v=3N4LsUh49Xo does a wonderful job explaining how to get python and arduino to communicate. The only problem is that it's in Spanish. You can still copy down the code and get something working though. Essentially, the code on python sends a message to the Arduino to initialize and the Ardiunio sends a message back that it has initialized. Our next steps are to combine the facial recognition python script with Sabrina's arduino code.

-Ever and Alli

12-16-2017

We did a thing?! We have finally created code for python that can communicate with the arduino that can make the arduino flash when a face is recognized. 
So, what we did was that we took the code we had for facial recognition -if a face is recognized, the happiness_index is set to 1, if not it's set to 0- and we sent a string to the arduino for each of these states. We then had the arduino read the strings. If the length of the string is equal to 9 (the length of the word 'happiness'), then the light blinks. Else, the LED is off. All of the code is here for now: https://github.com/EverardoG/Webcam-Face-Detect. Peekaboo.py is the python peekaboo code and arduino_peekabo.ino

This is really exciting :)  

-Ever and Alli