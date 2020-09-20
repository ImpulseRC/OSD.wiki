# Introduction
ImpulseOSD has some 


# Replay arrow/GoPro Finder configuration

V84.25 and above: The Replay arrow/GoPro Finder can be activated AFTER you fly or you have a previously stored flight path. The arrow will point to the next recorded point within the flight path. On graphical OSDs like the WolfPDB V3 and ApexOSD the arrow turns into a huge arrow filling the entire screen, so it can be easily identified on an FPV watch. How to setup/use the GoPro Finder feature, please read [here](https://github.com/ImpulseRC/OSD/wiki/Firmware:-GPS#gopro-finder-how-to)

Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP** and then **GPS**, then **REPLAY SETUP**
   * **REPLAY AUX:** AUX channel to activate the Replay arrow (AUX1-AUX7).
   * **REPLAY RANGE:** Switch range that will activate the Replay arrow.
   * **SAVE+EXIT:** Save all changes (and also changes made in other menus except the VTX menu) and exit the menu.
   * **BACK:** Go back to GPS Menu. Changes are not discarded, but they are not saved until you exit with **SAVE+EXIT** from any menu.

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

# GPS Advanced configuration
**NOTE: Do not mess with these settings if you have a M8N GPS. These are only intended for M8Q users! If you are flying in an area without SBAS support you can try turning it off (also on M8N). Do not change the satellite setting on a M8N module - that can lead to unstable results during RTH!**

Enter the menu (yaw left while disarmed for more than two seconds), go to **SETUP**, then **GPS** and then **ADVANCED**
   * **SBAS:** Altitude can be displayed relative to your home position(default) or sea level.
   * **SATELLITES:** You can choose if the satellite label displays the satellites which are actually used by the GPS (USED) or the satellites that it sees (AVAILABLE). The AVAILABLE setting will result in a higher satellite number displayed.
   * **SAVE+EXIT:** Save all changes (and also changes made in other menus except the VTX menu) and exit the menu.
   * **BACK:** Go back to GPS menu. Changes are not discarded, but they are not saved until you exit with **SAVE+EXIT** from any menu.