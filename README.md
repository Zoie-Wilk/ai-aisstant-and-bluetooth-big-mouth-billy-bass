This is my crack at a state-based approach to automating a Big Mouth Billy Bass. 
 
 The two fish motors are driven through an L298N H-bridge. This wiring uses one
 GPIO pair per motor and requires the driver's ENA/ENB jumpers to be installed.

 Text-to-speech is sent to the amplifier inputs using PWM on GPIO1 and GPIO2.

 Most of this work was based on the code written by jswett77, and can be found here:
 https://github.com/jswett77/big_mouth/blob/master/billy.ino

 Donald Bell wrote the initial code for getting a Billy Bass to react to audio input,
 and his project can be found on Instructables here:
 https://www.instructables.com/id/Animate-a-Billy-Bass-Mouth-With-Any-Audio-Source/

 
