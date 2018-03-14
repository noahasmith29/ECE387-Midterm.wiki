**TouchOSC**

The TouchOSC interface I created, online source shows how to make a blank rectangle button but not how to add labels or change the fill or shape of the button.

**Processing Code**

The Processing code was modified from being used to light an LED with one button to play a piezo with 3 buttons. It was also modified to account for the new buttons by adding new values for them to be stored into and expanding the existing array for the buttons to hold them as well. The serial baud rate was changed to 115200 from 9600 to increase the response time of Arduino to input changes from iPhone. Code was added to send the extra serial messages required for the Arduino to play the other songs added and 2 more ellipses were created to show on the computer when the buttons are pressed on the iPhone.

**Arduino Code**

The Arduino code has the most added value from the original code. The code for the Mario melody and the LED button control were combined, with the original parts being the note definitions, Mario melody notes, Mario tempo, parts of the buzz method, the if statement for the initial serial read, and parts of the for loop for playing the melody. I added all the of the notes and tempo parts for the Star Wars theme and Darth Vader theme as well as creating 3 separate loops for the different songs. The serial messages were changed appropriately from the original to match the new incoming messages from the Processing software and the continuous checking if the button is turned off throughout the for loops was also added by me. In the 3 different buzz functions, I added the portion where the LEDs were turned on or off depending upon if the note is being played or not to cause the LEDs to turn on and off with the notes of the song being played.