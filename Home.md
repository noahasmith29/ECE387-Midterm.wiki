**iPhone Music Player**

**What is the iPhone Music Player?**

   The iPhone Music Player is an Arduino Uno powered piezo speaker that plays preset songs controlled by your iPhone. As each song is played, LEDs on the breadboard turn on and off while the notes are played. This can be great to create your own, cheap, personalized speaker with light effects.

**How it Works**

   The iPhone Music Player works with three major parts; an Arduino Uno, a computer with wifi, and an iPhone. The basic idea behind the implementation is the iPhone sends MIDI messages to the computer through the TouchOSC interface which then interprets the messages through the TouchOSC app and Processing software and relays serial messages to the Arduino which decides what song to play and how to light up the LEDs from the given serial input.

**Components**

   * Arduino Uno 
   * 4 LEDs
   * Wires/Resistors
   * Piezo Speaker
   * Computer with Wifi
   * iPhone
   * [TouchOSC](https://hexler.net/software/touchosc) computer/phone app
   * [Processing](https://processing.org/) (software)

**How its Made**

   The Arduino Uno is hooked up to 4 LEDs with 2 digital inputs for 2 LEDs and one digital input for the piezo speaker. Wires and resistors are utilized to appropriately control current to the LEDs. The Arduino then must be hooked up via a USB cable to the computer to allow the computer to send the Arduino code and signals from the iPhone.
 
   Then the TouchOSC interface for the phone must be created on the computer. Opening the application on the computer displays a blank screen similar to that of an iPhone. The appropriate Apple device can be selected and then buttons and other toggles may be added onto the display. <br/> <br/>
<img src = "https://github.com/noahasmith29/ECE387-Midterm/blob/master/images/TouchOSC.png" width = "400" height = "400">
<br/>
Initial TouchOSC screen


