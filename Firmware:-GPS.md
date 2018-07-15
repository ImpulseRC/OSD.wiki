# Introduction
ImpulseOSD supports Ublox M8N based GPS modules. There is no need to configure anything in the GPS since it is auto configured by ImpulseOSD during plug-in.

**Magnetometer is completely optional**

It is not necessary to use a magnetometer for the home arrow or compass direction to work. The only advantage of the magnetometer: The compass will show the correct value when you are not moving (sitting on the ground or hovering on the same spot). Using a magnetometer involves several steps of manual calibration for it to work correctly. We strongly advise not to use a magnetometer if you are a beginner or this already sounds too complicated for you.

# Mounting your GPS module
We recommend to mount the GPS on top of your GoPro mount or on top of your GoPro with the cables coming out in the back. You can also mount the module in the back of your back 180 degrees rotated, however that will require a change in the GPS configuration mentioned below.

# GPS configuration
It should not be necessary to configure anything if you mounted your GPS module as suggested.

Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP** and then **GPS**
   * **COMPASS FLIP:** If your arrow is pointing away from you, try turning the compass flip on.
   * **ALTITUDE MODE:** Altitude can be displayed relative to your home position(default) or sea level.
   * **GPS COORDINATES:** You can choose between decimal(default) or DMS GPS coordinate display.
   * **COORD. SPACE:** GPS coordinates can be displayed in two or one lines - depending on your desired OSD layout.
   * **SAVE+EXIT:** Save all changes (and also changes made in other menus except the VTX menu) and exit the menu.
   * **BACK:** Go back to Main Menu. Changes are not discarded, but they are not saved until you exit with **SAVE+EXIT** from any menu.

# Magnetometer support
Will follow up soon with Magnetometer manual.