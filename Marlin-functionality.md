This page describes the major and minor ways
that the functionality of our builds is different
from the stock Dagoma firmware.

* [General bug fixes](#general-bug-fixes)
* [Language support](#language-support)
* [LCD improvements](#lcd-improvements)
* [Probe Offset Wizard](#probe-offset-wizard) (similar to the Dagoma App offset function)
* [Linear Advance](#linear-advance)
* Some [small speed improvements](#small-speed-improvements)
* [Alternative Bed Levelling](#alternative-bed-levelling) (and a Probe accuracy assessment)
* [Improved filament changing](#improved-filament-changing)
* [Host action commands ](#host-action-commands)
  (allowing e.g. Octoprint to provide some functionality 
  on DE200s without a screen that would otherwise be unavailable)
* Support in [experimental builds](#experimental-builds) for:
  * Bilinear and unified bed levelling
  * Input shaping (to prevent "ringing" due to resonance)
  * S-curves (another way to reduce "ringing" by having smoother changes of direction)
  * MPC (improved hotend temperature control) and associated autotuning
  * Junction Deviation (another way of reducing issues due to instantaneous changes of direction on sharp corners)
  * Anti-Backlash support and associated autotuning
  * Adaptive Smoothing (another way of reducing ringing on diagonal moves)

## General bug fixes

Leaving aside improved functionality,
the Dagoma version is based on Marlin 1.1.0 RC6
(which was the best available at the time
that the Discovery was announced)
plus extensive Dagoma provided enhancements 
on top to provide additional functionality
not available in Marlin at the time.

However in the interim, 
the base Marlin code has moved on a lot, 
both with new functionality and
with bug fixes to existing functionality,
particularly in functionality that was
fairly new at the time of v1.1.0RC6
(such as Arc support).

Due to these bug fixes, 
it is expected that print quality 
should be substantially better in these builds.

In particular, *use of Arc moves is likely to be significantly better,
and use of ArcWelder plugins for Cura and / or Octoprint should be evaluated*.

## Language support

Whilst matrix builds of all options 
are limited to the Dagoma stock languages
(no LCD, English, French and German),
manually triggered automated builds are available
for all options in all the other languages supported
as standard by Marlin.

Cyrilic and / or Japanese 

## LCD improvements

Aside from being the means of accessing other new functionality,
the primary improvement to the LCD is with the "encoder" -
the knob that is used to navigate the menus and change settings.

The direction of this knob in Dagoma builds 
was somewhat counter intuitive -
turning the knob clockwise was up and to the left was down -
and in our builds this is reversed.
It takes a little getting used to, but it is more sensible.

The accuracy of the encoder has been improved - 
values change one per step rather than 4 per step.

The idle time before the screen reverts back from menus to the status screen
has been increased from 15secs to 30secs.
This is a balance between:

* the time being short and reverting to the status screen 
  when you look away for a few secs,
  requiring you to navigate back to where you were previously; and
* the time being so long that you cannot wait for reversion,
  and need to scroll and click the back line several times
  to get back to the status screen.

There are also some community improvements to the status screen icons
to provide a layer count and a countdown timer,
that are planned to be ported in -
however these were written for Marlin v1 and
will require some effort to convert to work with v2.1.

Some other minor changes:

* Scrolling messages that are wider than the screen
* Beep when you change the Feedrate on the status screen
* Double click for Z moves (during idle) or Z-babysteps (whilst printing)
* A Printer Information menu, 
  which includes details of Dagoma options, 
  non-Dagoma hardware,
  and experimental functionality that the specific build supports

## Probe Offset Wizard (similar to the Dagoma App offset function)

From the LCD menus, you can now 
navigate to the Probe Offset Wizard
(`Motion` / `Z Probe Wizard`),
and this provides functionality similar 
to the DagomaApp print offset functionality
("A perfect print").

In other words, you put a piece of paper/card
between the bed and the nozzle 
and lower the head until the paper is 
partly held against the bed by the nozzle.

So now this functionality is available
on the printer without the need to connect it to
your computer and work out where the DagomaApp is located.

## Linear Advance

`Linear Advance` is a means of reducing variations in
line width that result from changes of speed.

In essence the filament needs some pressure behind it 
to be pushed out of the small nozzle hole,
and at the start of a line the pressure hasn't built up enough
so the line is thinner than it should be,
whilst at the end of the line there is still too much pressure
and too much filament is extruded.

Linear Advance pushes the filament a little more 
at the start of a line in order that
the line starts at full width,
and pushes the filament a little less at the end
in order that as the head slows you don't get too much 
filament oozing out.

Linear Advance has a single control value,
and if this value is zero,
then there is effectively no change to how the extruder operates.

We are therefore able to enable Linear Advance as a permanent
feature, with the control value of zero meaning that it has no
impact until you manually change this value via the LCD menus
or using [`M900` Gcode command](https://marlinfw.org/docs/gcode/M900.html).

Once we have some real-life experience of Linear Advance,
we will post some recommended settings.

## Small speed improvements

A few tweaks have been made for small speed improvements:

* Faster maximum z-speed
* Faster boot - shorter splash screen
* Faster temperature stabilisation window

## Alternative Bed Levelling

The Linear Bed Levelling function from stock Dagoma firmware is retained
for non-experimental builds because the stock bed seems to retain its flatness,
the bed levelling designed to deal with height differences between the two z-screws,
and a bed slope in the Y-direction (rather than curvature of the bed itself).

However the number of points used for Linear bed levelling 
has been increased from 4 (2x2) to 9 (3x3).

The travel speeds and distances during Bed Levelling have also been optimised.

In addition, a Probe Repeatability test is included 
to measure the deviation across 10 probe tests. 
This can be run either from the LCD menus (`Motion` / `M48 Probe Test`)
or using the [`M48` Gcode command](https://marlinfw.org/docs/gcode/M048.html).
A value of below 0.01mm should be acceptable.

Bilinear and Unified bed levelling are also available for evaluation as experimental builds.

## Improved filament changing

To be written.

## Host action commands 

`Host action commands` are a means for the firmware 
to notify a USB host (e.g. Octoprint or similar) 
that something has happened,
so that the host can prompt the user 
or take some kind of automated action.
It is most useful when your DiscoEasy 
doesn't have an LCD screen,
but it still works if you do have an LCD screen.

Support for Host Action commands is built into Octoprint as standard.

The following responses can be sent from Marlin to the host
(and those handled by Octoprint are starred):

| Response | Description |
|-|-|
| //action:start | Tell the host to start the currently selected print job. |
| //action:pause | Tell the host to pause the print job. |
| //action:resume | Tell the host to resume the print job. |
| //action:disconnect | Tell the host to disconnect from the printer. |
| //action:cancel | Tell the host to abort the current job. |
| //action:out_of_filament T<extruder_id> | Tell the host that an extruder's filament is out or jammed. Host should issue a pause and can offer better help to the user. For backwards-compatibility it should be followed by the pause action.
| //action:paused | Tell the host that a printer-controlled print job was paused. |
| //action:resumed | Tell the host that a printer-controlled print job was resumed. |
| //action:probe_rewipe | Display a "G29 Probing Retrying" alert. |
| //action:probe_failed | Cancel the print job and display a "G29 Probing Failed" alert. |
| //action:sd_inserted | The SD card was inserted. Hosts should update internal state as needed. |
| //action:sd_ejected | The SD card was ejected. Hosts should update internal state as needed. |
| //action:sd_updated | The SD card was updated. Hosts should update internal state as needed. |

In addition, by using [`M1181`](https://marlinfw.org/docs/gcode/M118.html) in your Gcode,
your slicer can send any text to the host that can be for information or for action response.
If you enable the `Action Command Prompt support` plugin then the following additional commands are supported:

| Response | Description |
|-|-|
| //action:prompt_begin <message> | Starts the definition of a prompt dialog. <message> is the message to display to the user. Will be ignored if a dialog is already defined. |
| //action:prompt_choice <text> | Defines a choice with the associated <text>. Will be ignored if no dialog has been defined yet. |
| //action:prompt_button <text> | Same as prompt_choice. |
| //action:prompt_show | Tells OctoPrint that the dialog is now fully defined and to prompt the user. Will be ignored if no dialog is defined yet. |
| //action:prompt_end | Tells OctoPrint that the dialog should now be closed (e.g. the user made the choice on the printer directly instead of through OctoPrint). Will be ignored if no dialog is defined yet. |

## Experimental builds

Experimental builds are also defined to enable one of the following advanced functions purely for evaluation:

* BLtouch / TouchMI
* Bilinear and unified bed levelling
* Input shaping (to prevent "ringing" due to resonance)
* S-curves (another way to reduce "ringing" by having smoother changes of direction)
* MPC (improved hotend temperature control) and associated autotuning
* Junction Deviation (another way of reducing issues due to instantaneous changes of direction on sharp corners)
* Anti-Backlash support and associated autotuning
* Adaptive Smoothing (another way of reducing ringing on diagonal moves)

Builds for each of these are automatically generated for the stock DE200+LCD but any one of these can be included in any manually initiated build workflow.

The intention here is to evaluate how well these perform on the DE200 and to tweak settings,
and then to either:

* Enable this functionality as standard for all builds 
  **providing** that the impact on quality is always either neutral or positive and never negative
  (e.g. see [Linear Advance](linear-advance); or
* Provide the ability to build this in combination with other options as part of the automated build process.

### BLtouch / TouchMi

BLtouch support is **PARTLY** enabled as standard, 
however the position of the sensor is dependent on the bespoke head it is attached to,
and so the support is unlikely to work out-of-the-box.

The reasons that e.g. bltouch is not supported are:

* bltouch connection pins are not standardised
* bltouch mounting positions are not standardised - and so the nozzle-offsets are unknown
* there are no standarised Thingiverse Things for either the mount or for the firmware that
  can be used as the basis for configuration, the closest being a Z122 head + bltouch that does
  not have matching firmware or the nozzle-offsets defined

However, making it work by downloading the code, 
adding the options to the `configuration.h` file
and compiling it using PlatformIO should be fairly easy. 

### Bilinear bed-levelling 

The standard Linear Bed Levelling is great for build plates that are genuinely flat,
and compensates very well for the bed itself not being parallel to the X or Y axes,
however if your bed has curves rather than being genuinely flat, 
Bilinear or Unified bed-levelling will give a better result.

[Marlin recommends](https://marlinfw.org/docs/features/auto_bed_leveling.html) 
that Bilinear bed-levelling is used, 
and in theory this is a superset of Linear levelling 
and should give the same or better results in all cases.
If experiences with the experimental build show this to be true
then the standard build may switch to Bilinear bed-levelling as standard
at some future point.

### [Unified Bed Levelling](https://marlinfw.org/docs/features/unified_bed_leveling.html)
### [Input shaping](https://marlinfw.org/docs/features/input_shaping.html)
### [S-Curve Acceleration](https://github.com/synthetos/TinyG/wiki/Jerk-Controlled-Motion-Explained)
### [Model Predictive Temperature Control](https://marlinfw.org/docs/features/model_predictive_control.html)
### [Junction deviation](https://www.reddit.com/r/3Dprinting/comments/dx8bdb/here_is_why_you_should_disable_junction_deviation/)

### Direct stepping
Direct stepping is a completely different way of sending instructions to the printer from normal Gcode,
and requires a different set of host software.

You can read more about this on the [Reprap site](https://reprap.org/wiki/Direct_Stepping)
and read about host support software called [Step Daemon here](https://github.com/colinrgodsey/step-daemon)

### Klipper Support

I know nothing about Klipper and 
whether / how it might be supported by a Marlin build,
but if it is possible it would be great to add this at a later date.

## Discussions, Issues, Changes and Support

Discussions inc. feedback, Issues and Pull-Requests are all welcome,
particularly where you have tested the improvements yourself,
and the author is favourable to supporting
any DE200 configuration using commonly available components
other than already supported here.
