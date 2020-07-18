# Introduction
ImpulseOSD supports Ublox M8N and also the faster M8Q based GPS modules. There is no need to configure anything in the GPS since it is auto configured by ImpulseOSD during plug-in.

Betaflight users please make sure you read the GPS section [here](https://github.com/ImpulseRC/OSD/wiki/Betaflight-and-ImpulseOSD:-Please-read!!!).

**Magnetometer is completely optional - but recommended for GoPro Finder**

It is not necessary to use a magnetometer for the home arrow or compass direction to work. With ImpulseOSD V39.12 or higher you have the option to "Trust" your magnetometer - in that case it will always use the mag data which results in a faster and smoother home arrow! Only activate the "Trust" option if you are 100% sure your magnetometer works correctly! Using a magnetometer involves several steps of manual calibration for it to work correctly. We strongly advise not to use a magnetometer if you are a beginner or this already sounds too complicated for you.

**Attention CRSF/SBUS users:** If you are not using a KISS or BF FC it is not recommended to use a Magnetometer. The tilt correction won't work (since we cannot get the accelerometer data from the FC) so the mag will only display the correct heading if it is level to the ground. 

# Mounting your GPS/Mag module
If you only want to use GPS you can mount the module anywhere you like as long as it is not obstructed to the sky while flying or sitting on the ground.

For Magnetometer use we recommend mounting the module so the arrow or notch on the module points towards forward flying movement. You can also mount the module 90 or 180 degrees rotated, however that will require a change in the Magnetometer configuration further below.

# GPS configuration

Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP** and then **GPS**
   * **DISPLAY RELATED** Configures look and feel of GPS data displayed.
   * **REPLAY SETUP** Configures the Replay Arrow/GoPro Finder.
   * **ADVANCED** Advanced GPS settings. Please do not change any of these settings if you have a M8N GPS (for M8Q only!!!).
   * **MAGNETOMETER** Configuration and calibration of your magnetometer.
   * **SAVE+EXIT:** Save all changes (and also changes made in other menus except the VTX menu) and exit the menu.
   * **BACK:** Go back to Config Menu. Changes are not discarded, but they are not saved until you exit with **SAVE+EXIT** from any menu.

# GPS Display Related configuration

Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP** and then **GPS**, then **DISPLAY RELATED**
   * **ALTITUDE MODE:** Altitude can be displayed relative to your home position(default) or sea level.
   * **GPS COORDINATES:** You can choose between decimal(default) or DMS GPS coordinate display.
   * **COORD. SPACE:** GPS coordinates can be displayed in two or one lines - depending on your desired OSD layout.
   * **3D SPEED:** This will convert the 2D speed measured by the GPS into 3D if you are doing e.g. a long dive off a mountain.
   * **TIME ZONE:** The time zone you are in - usually set by the Windows GUI.
   * **TIME FORMAT:** 24h or 12h (AM/PM) format.
   * **SAVE+EXIT:** Save all changes (and also changes made in other menus except the VTX menu) and exit the menu.
   * **BACK:** Go back to GPS Menu. Changes are not discarded, but they are not saved until you exit with **SAVE+EXIT** from any menu.

# Replay arrow/GoPro Finder configuration

V84.25 and above: The Replay arrow/GoPro Finder can be activated AFTER you fly or you have a previously stored flight path. The arrow will point to the next recorded point within the flight path. On graphical OSDs like the WolfPDB V3 and ApexOSD the arrow turns into a huge arrow filling the entire screen, so it can be easily identified on an FPV watch. How to setup/use the GoPro Finder feature, please read [here](https://github.com/ImpulseRC/OSD/wiki/Firmware:-GPS#gopro-finder-how-to)

Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP** and then **GPS**, then **REPLAY SETUP**
   * **REPLAY AUX:** AUX channel to activate the Replay arrow (AUX1-AUX7).
   * **REPLAY RANGE:** Switch range that will activate the Replay arrow.
   * **SAVE+EXIT:** Save all changes (and also changes made in other menus except the VTX menu) and exit the menu.
   * **BACK:** Go back to GPS Menu. Changes are not discarded, but they are not saved until you exit with **SAVE+EXIT** from any menu.

# GPS Advanced configuration
**NOTE: Do not mess with these settings if you have a M8N GPS. These are only intended for M8Q users! If you are flying in an area without SBAS support you can try turning it off (also on M8N). Do not change the satellite setting on a M8N module - that can lead to unstable results during RTH!**

Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP**, then **GPS** and then **ADVANCED**
   * **SBAS:** Altitude can be displayed relative to your home position(default) or sea level.
   * **SATELLITES:** You can choose if the satellite label displays the satellites which are actually used by the GPS (USED) or the satellites that it sees (AVAILABLE). The AVAILABLE setting will result in a higher satellite number displayed.
   * **SAVE+EXIT:** Save all changes (and also changes made in other menus except the VTX menu) and exit the menu.
   * **BACK:** Go back to GPS menu. Changes are not discarded, but they are not saved until you exit with **SAVE+EXIT** from any menu.

# Magnetometer configuration

Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP** and then **GPS** and then **MAGNETOMETER**
   * **COMPASS FLIP:** If your arrow is pointing away from you, try turning the compass flip on.
   * **MAGNET DECL.:** Magnetic declination in Degrees. Find out your magnetic declination parameters [here.](https://www.magnetic-declination.com/)
   * **MAGNET DECL.:** Magnetic declination in Minutes. Find out your magnetic declination parameters [here.](https://www.magnetic-declination.com/)
   * **MAGNETOMETER CALIBRATION** Starts the Magnetometer calibration. Please read the instruction below for a proper calibration!
   * **TRUST MAGNET.:** OFF: The magnetometer data will only be used for the compass label if the GPS is below 10 kph. ON: The magnetometer data will be used at all times. Double check that your home arrow is pointing in the right direction! Follow instructions below!
   * **TRUST MAG RTH:** OFF: GPS course will be sent to KISS for RTH. ON: MAG data will be sent to KISS for RTH. Double check that your home arrow is pointing in the right direction before you activate this setting! Follow instructions below!
   * **SAVE+EXIT:** Save all changes (and also changes made in other menus except the VTX menu) and exit the menu.
   * **BACK:** Go back to GPS Menu. Changes are not discarded, but they are not saved until you exit with **SAVE+EXIT** from any menu.

# Magnetometer support
Setting up the magnetometer requires a calibration, and a manual correction using the magnetic declination parameters. If you choose to connect your magnetometer we strongly recommend that you double check it is pointing the right way no matter how you turn your quad.

Hardware support:
* HMC5883L
* QMC5883L
* IST8308
* LIS3MDL (implemented, but not tested)

# Magnetometer Step 1: Configure tilt correction
Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP**, then **GPS** and finally **MAGNETOMETER**.

ImpulseOSD needs to know at what angle you have your magnetometer tilted, so please enter the value under **TILT CORRECTION**. Default is 0 degrees which assumes it is mounted parallel to the FC. 

# Magnetometer Step 2: Calibration
For the calibration to work, you must activate the Accelerometer on your FC. For KISS you don't have to do anything, BF users must activate the Accelerometer in the Configurator!

Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP**, then **GPS** and finally **MAGNETOMETER**.

Roll right on **MAGNETOMETER CALIBRATION** and turn your quad slowly multiple times around all 3 axes: Roll, Pitch and Yaw. You have 60 seconds to complete the calibration. Magnetometers tend to have different readings when they warm up, so doing the calibration twice sometimes yields better results.

# Magnetometer Step 3: Magnetic declination and offset correction
Now that the tilt correction and calibration is set properly, we need to double check if the magnetometer displays the correct heading. Move your quad to an area with little magnetic distortions (go out in a field) and align it on the ground to a certain heading (e.g. 0 degrees or 180 degrees) using the compass app on your phone or any other compass you trust. Do not hold the phone/compass too close to your quad/magnetometer as this can cause interference and cause your phone and magnetometer to report false readings!

Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP**, then **GPS** and finally **MAGNETOMETER**.

First you should enter your magnetic declination settings as a baseline, you can find them [here.](https://www.magnetic-declination.com/)
On the bottom of the screen it will show the current heading under **COMPASS RAW DEGREES**. You can use this as an aid to correct the compass offset. Use the **MAGNET DECL.** adjustments to correct the heading value so it corresponds with your reference compass (e.g. phone compass app). The upper adjustment is a course adjustment, the lower a fine adjustment.

Once you have aligned the magnetometer, turn your quad to a different heading and double check again with your reference compass.

If you are sure that the magnetometer shows the right direction even if you tilt your quad slightly and point it in different directions - you can activate the option **TRUST MAGNET.** That will drastically speed up your home arrow. Fly around yourself in close range and double check if your home arrow points towards home. If your home arrow points correctly home in all situations then you can activate the **TRUST MAG RTH** setting - then KISS/BF can take advantage of the mag data as well.

# Barometer support
With ImpulseOSD V79.23 and higher Barometer support was introduced. Using a Barometer is completely optional. Here are the benefits of using a Barometer:

* Smoother and more reactive altitude measurement vs. using GPS data
* More precise 3D speed calculation
* Smoother RTH experience

We strongly recommend covering the barometer with open cell foam - the same foam that is used for covering microphones. This will greatly reduce the effect of wind or prop wash affecting the reading from the Barometer. The following (external) Barometer hardware is supported:

* BMP388
* MS5611 (V84.25 and above)

The Barometer hardware must be connected to the i2c pads SCL and SDA like the Magnetometer. Since i2c is a bus, you can connect a Barometer and Magnetometer at the same time!

There is no need to calibrate the Barometer or change any settings. You just connect it and it replaces the altitude reading and temperature reading with its sensor readings.

# GoPro Finder How-To (V84.25 and above)
**Using a well calibrated Magnetometer is strongly recommended for this feature.**

Make sure you have the Replay Arrow turned on as an OSD label and configured an AUX switch and range for it. We also strongly recommend having PIT BOOT set up so your VTX stays nice and cool while you are walking around with the quad in your hand trying to find your lost GoPro.

**Apex OSD and Wolf V3 users please read here:**

1. DO NOT UNPLUG YOUR LIPO YET!!!
2. Save your flight path in the statistics screens on page 4 (hold yaw left and roll right at the same time until it says FLIGHT PATH SAVED on the OSD)
3. Unplug Lipo
4. **PLEASE, PLEASE take off your props!!!** ImpulseRC will not take any responsibility for personal injury due to using the GoPro Finder! YOU HAVE BEEN WARNED!
5. Plug (fresh) Lipo back in, flip AUX switch for Replay arrow.
6. Mount FPV watch - if you have one - on quad
7. Follow the directions of the arrow. Works best if one holds the quad following the arrow and a few friends search the area around it.

**Wolf V1 and V2 users please read here:**

This feature is not officially supported by ImpulseRC on Wolf V1 and V2. It is unsafe, since the flight path cannot be stored (not enough space on MCU) and will be lost if you unplug your battery. So you will have to take the props off while the quad is plugged in or walk around with a powered quad with props on which is very dangerous. **YOU HAVE BEEN WARNED!**

If you choose to ignore our warning, you can try the following at your own risk:

1. DO NOT UNPLUG YOUR LIPO!!!
2. Flip AUX switch for Replay arrow.
3. The Wolf V1 and V2 only support a small arrow, so keep watching in your goggles by taking them on and off where you need to go next.
4. Follow the directions of the arrow. Works best if one holds the quad following the arrow and a few friends search the area around it.