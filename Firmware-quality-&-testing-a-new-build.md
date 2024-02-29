In an ideal world, 
each and every line of code in Marlin,
and each and every configuration setting in a firmware build 
would be perfect - but real life isn't like that.

A bad firmware build, with bugs or misconfigurations,
can have serious consequences.
Hotends can melt, mechanics can grind or crash,
and in the worse case house fires can start.

Good firmware builds have settings that reflect the actual hardware,
and tried and tested code that not only doesn't cause these sorts of consequences,
but also has safeguards to ensure that broken hardware (like temperature sensors)
cause machines to shut down rather than overheat.

## Our firmware quality

The good news about the builds in this Github repo is that:

1. Our builds are based on tried-and-tested Marlin firmware code 
   that is in use in literally millions of 3D printers -
   and we have made only configuration changes and trivial code changes
   (like the position of menu items - and these changes have been
   submitted as PRs to the Marlin main code base).
   It is not known how many bugs exist(ed) in the 
   Dagoma Marlin v1.1.0RC6 code base, 
   but almost all of them will have been fixed by v2.1.2.2
   so logically it is likely that the print quality will be better.
   And indeed, those enthusiasts who have already built firmware for
   their specific machines based on e.g. v1.1.9 or v2.1 have
   anecdotally reported better results.

2. The configuration settings have almost all been taken 
   from tried-and-tested Dagoma DE200 firmware.
   Although these settings were used for a much earlier 
   (and less advanced - and also buggier) version of Marlin,
   they still apply to the new code.
   All reasonable efforts have been made to ensure that the known
   safe settings in other DE200 builds have been copied correctly into
   this set of builds.

3. Testing of the core settings that are used in all the variant builds
   have been properly tested by the author.
   Obviously it is not possible to test every possible combination of circumstances, 
   but the build for the Stock+LCD+White-Thermistor variant has been formally tested
   and used successfully in production.

4. Where autotune routines exist, those Dagoma configuration settings known to be guesses (like PID and MPC values)
   have been adjusted using these automated calculations -
   and these are likely to result in better rather than worse operation.

## Essential tests when you start to use our firmware...

... especially if you think you are the first person to use a particular variant.

(These tests assume that you have an LCD.
If you don't then you need to try to work out what 
Gcodes to run to perform equivalent tests.)

1. Load the new firmware and let the printer sit idle for a few minutes. 
   Aside from displaying a splash screen, nothing should be happening.
   in particular check that the hotend temp is not increasing,
   and if it is, turn off and seek support.

2. Try out the LCD encoder (the knob). 
   Does clicking bring up menus?
   Can you scroll up and down?
   (Remember - the encoder in our builds works in the 
   opposite direction from the Dagoma firmware.)
   The Marlin v2.1 menu structure is somewhat different to
   Dagoma's v1.1 menu structure, so
   navigate the menus in a methodical way to
   get a feel for what functionality is available,
   and where it is in the menus.
   (Don't worry - you will get a lot more chances
   to learn and remember as you continue testing 
   and then start to use it to print.)

3. Navigate to the About Printer menu and check what features are listed
   under the Printer name? Do they match your printer?

4. Navigate to the Temperature menu and turn the print cooling fan on.
   Does the fan operate?
   Does the fan icon animate?
   Turn the fan off again.

5. Navigate to the Temperature menu and set the nozzle temperature to 51C.
   This is hot enough to turn on the hotend fan, 
   but not hot enough to melt the head.
   Check that the temperature rises to 51/52C and stays there,
   and that the fan comes on.
   If the fan doesn't come on, or the temperature keeps rising,
   turn the machine's power switch off and on to reset the printer,

or unplug it from the mains electricity,
   and then seek support.

6. If you have a heated bed, do the same for the bed by setting a bed temp of 30C.
   Does the temperature stabilise at 30C. If not turn off and seek support.

7. Now navigate to the Auto Home menu and check 
   that your printer homes correctly in all 3 directions.
   Be ready to turn it off immediately if anything starts grinding.

8. Now try the M48 Probe Test to check that the probe is reasonably accurate?
   Is the reported variance below 0.01mm?

9. If you use SD cards, format an SD card with FAT file system and insert it.
   Does the display show a file listing?

10. Navigate to and select Preheat PLA.
    Check that the temperature rises to your PLA temp (default 180C) and stabilises.
    Now select Cooldown from the menu, 
    and check that the hotend cools to room temperature.

11. Navigate to the Change Filament menu and try out the change filament functionality.
    First the hotend will heat, 
    then it will retract and then rapidly expel the existing filament,
    and prompt you to insert new filament.
    If you have Extruder+ with the filament sensor,
    it will detect you inserting the filament and start loading it,
    otherwise you will need to click the encoder to start loading it.
    Check that a few cm of filament is extruded from the hotend.
    Then run Cooldown from the menus.


12. Navigate to Configuration / Advanced Settings / Temperature and node the values displayed.
    Then run the Autotune, and note the new values. How different are they?
    If they are wildly different, turn your printer off and on and run a preheat cycle,
    watching how the temperature changes as it nears the target and stabilises.
    Now execute Cooldown.
    When the printer is cool, run Autotune again, allow it to cool again, 
    and repeat the temperature stabilisation test.
    Was the stabilisation with the new settings better or worse than the old ones?
    If the new ones were better, execute Save Settings from the menus.
    Then if you have a Heated Bed, do the same for your Bed Temperature settings.

After all the above actions, you have tested pretty much all of the basic functionality.
And this is the point that you can start to calibrate your printer with the new firmware.

## Calibration

Calibration is the means by which you optimise 
and fine tune the settings for your specific printer,
whose should be identical to other printers of the same specification 
but where in reality the hardware will be slightly different in one or more minor ways.

The first set of calibrations is for the mechanical distances.

### Extruder calibration

1. First we need to calibrate the extruder(s) 
   so that they push exactly the calculated length of filament
   through the hotend.

Unload the filament, 
then feed just enough filament through the extruder that it appears on the output side
and then power cycle the printer to set the extrusion amount to zero.

Use a tape measure to measure 25cm / 250mm from the input side of the extruder,
and put a piece of sticky tape on the filament exactly that distance along.
Now navigate to the Motion / Extruder menu and manually increase the extrusion
amount from zero to exactly 200mm.
When the extruder stops moving, measure the distance to the tape again
(which ideally should now be exactly 5cm / 50mm), but it probably won't be exactly that.
 
So now we need to calculate how much filament 
was actually pushed through the extruder,
calculate what the stepper motor steps per mm 
should have been (cf. what it is currently using),
and store this revised value in the EEPROM settings memory.

Actual distance = 250 - remaining filament distance.

Actual steps/mm = (200 / actual distance) * current steps per mm.

On the Dagoma 1.1.0RC6 firmware, my actual extruder steps/mm were 96.4 when the theoretical default is 98.
On our Marlin 2.1.2.2 firmware, my actual extruder steps/mm were xx.x rather than 98.

Now you go to the menus and change the Extruder steps/mm to the newly calculated value.

(In practice, I normally take a value that is slightly less far away from the current values and then retest,
as I have found that often the new calculated values are further away from the original than they should be,
and so I prefer to iterate to the correct values instead.)

Then repeat this test and check that you now extrude the exact correct amount of filament.

### Setting the Z offset

If you already know how to do this using the Dagoma App, 
then you can continue to do so if you wish.
However if you have an LCD screen, 
then our firmware builds include a Z Offset Wizard which
does the same thing without needing a PC.

1. Navigate to the Motion / Z Probe Wizard Menu.
   The machine will home.

2. Put your normal piece of paper or card under the nozzle and
   use the menus to lower the head until you get your normal amount
   of friction on the paper / card. Then click Done.

Anecdotal note: On Dagoma v1.1.0RC6 my offset was -2.2.
On our Marlin v2.1.2.2 I found the same offset was -1.8.
I have no idea why!!

### XYZ calibration

Now finally we get to print something, even if it is only  calibration cube.

