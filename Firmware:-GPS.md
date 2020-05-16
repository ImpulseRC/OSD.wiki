# Introduction
ImpulseOSD supports Ublox M8N based GPS modules. There is no need to configure anything in the GPS since it is auto configured by ImpulseOSD during plug-in.

Betaflight users please make sure you read the GPS section [here](https://github.com/ImpulseRC/OSD/wiki/Betaflight-WolfPDB:-Please-read!!!).

**Magnetometer is completely optional**

It is not necessary to use a magnetometer for the home arrow or compass direction to work. With ImpulseOSD V39.12 or higher you have the option to "Trust" your magnetometer - in that case it will always use the mag data which results in a much faster home arrow! Only activate the "Trust" option if you are 100% sure your magnetometer works correctly! Using a magnetometer involves several steps of manual calibration for it to work correctly. We strongly advise not to use a magnetometer if you are a beginner or this already sounds too complicated for you.

**Attention CRSF/SBUS users:** If you are not using a KISS or BF FC it is not recommended to use a Magnetometer. The tilt correction won't work (since we cannot get the accelerometer data from the FC) so the mag will only display the correct heading if it is level to the ground. 

# Mounting your GPS/Mag module
We recommend to mount the GPS/Mag module so the arrow or notch on the module points towards forward flying movement. You can also mount the module 90 or 180 degrees rotated, however that will require a change in the GPS configuration mentioned below.

# GPS configuration
It should not be necessary to configure anything if you mounted your GPS module as suggested.

Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP** and then **GPS** and then **MAGNETOMETER**
   * **COMPASS FLIP:** If your arrow is pointing away from you, try turning the compass flip on.
   * **ALTITUDE MODE:** Altitude can be displayed relative to your home position(default) or sea level.
   * **GPS COORDINATES:** You can choose between decimal(default) or DMS GPS coordinate display.
   * **COORD. SPACE:** GPS coordinates can be displayed in two or one lines - depending on your desired OSD layout.
   * **SAVE+EXIT:** Save all changes (and also changes made in other menus except the VTX menu) and exit the menu.
   * **BACK:** Go back to Main Menu. Changes are not discarded, but they are not saved until you exit with **SAVE+EXIT** from any menu.

# Magnetometer support
Setting up the magnetometer requires a calibration, and a manual correction using the magnetic declination parameters. If you choose to connect your magnetometer we strongly recommend that you double check it is pointing the right way no matter how you turn your quad.

Hardware support:
* HMC5883L
* QMC5883L
* LIS3MDL (implemented, but not tested)

# Magnetometer Step 1: Configure tilt correction
Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP**, then **GPS** and finally **MAGNETOMETER**.

If you have followed our suggestion to mount the GPS (including the magnetometer) on to of you GoPro camera mount, it is probably tilted by 30 or 40 degrees depending on what camera mount you are using. Magnetometers are sensitive against tilt and need to be corrected for that. ImpulseOSD needs to know at what angle you have your magnetometer tilted, so please enter the value under **TILT CORRECTION**. Default is 30 degrees. If you mounted it parallel to your FC, enter 0 degrees.

# Magnetometer Step 2: Calibration
For the calibration to work, you must activate the Accelerometer on your KISS/BF FC. For KISS simply put Level mode on an AUX channel (even if your radio does not use the AUX channel or you never plan to use it). For BF activate the Accelerometer in the configurator. In any case you must calibrate your Accelerometer first using the KISS/BF configuration GUIs!

Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP**, then **GPS** and finally **MAGNETOMETER**.

Roll right on **MAGNETOMETER CALIBRATION** and turn your quad slowly multiple times around all 3 axes: Roll, Pitch and Yaw. You have 60 seconds to complete the calibration.

# Magnetometer Step 3: Magnetic declination and offset correction
Now that the tilt correction and calibration is set properly, we need to double check if the magnetometer displays the correct heading. Move your quad to an area with little magnetic distortions (go out in a field) and align it on the ground to a certain heading (e.g. 0 degrees or 180 degrees) using the compass app on your phone or any other compass you trust.

Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP**, then **GPS** and finally **MAGNETOMETER**.

On the bottom of the screen it will show the current heading under **COMPASS RAW DEGREES**. You can use this as an aid to correct the compass offset. Use the **MAGNET DECL.** adjustments to correct the heading value so it corresponds with your reference compass (e.g. phone compass app). The upper adjustment is a course adjustment, the lower a fine adjustment.

Once you have aligned the magnetometer, turn your quad to a different heading and double check again with your reference compass.

If you are sure that the magnetometer shows the right direction even if you tilt your quad slightly and point it in different directions - you can activate the option **TRUST MAGNET.** That will drastically speed up your home arrow.
