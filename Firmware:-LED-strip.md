# Introduction
ImpulseOSD supports up to 64 LEDs using the common WS2812 protocol. We could drive even more LEDs, but felt 64 is more than sufficient for a mini quad application. Each LED can be configured with a different color and/or function which are explained further below. For easy configuration of the LEDs you can copy a single LED to many others with a LED copy feature.

**NOTE:** The 5V regulator on our OSD hardware are not capable of driving many LEDs!!! The WolfPDB has a 1.5A 5V regulator which we successfully tested with 8 LEDs using a Tramp or Unify HV. Be careful with a 5V VTX - that could burn out your regulator!!! Use a separate 5V regulator with a capacitor if you want to drive many LEDs.

# LED functions
   * **OFF:** LED is off.
   * **ON:** LED is on and will display the color configured under Color2.
   * **ARMED:** When disarmed, the LED uses the color configured under Color1. When armed, the LED uses the color configured under Color2.
   * **THROTTLE:** Depending on the throttle position, the LEDs will display a color which is interpolated between Color1 and Color2
   * **KNIGHT:** Anyone that remembers the car K.I.T.T. from the 80s series Knight Rider will know what this is - the rest can just quickly look it up on youtube ;) We recommend configuring at least 4 consecutive LEDs with **KNIGHT** mode (the original had 8 "LEDs")

