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

All these standard Dagoma options are built automatically.

In addition, several selected community enhancements are also supported as options:

* All other Marlin languages (mostly not tested - japanese / cyrilic language may need alternative fonts defining)
* Z122 head
* MKS standard pinouts (instead of the Dagoma special pinouts)
* Heated Bed (from atelier3d-shop.fr)

The configuration settings for these options have been taken
from various Thingiverse things and Github repos
that purport to support these modifications,
however none of these configurations have been tested.

Because the number of options is multiplicative,
adding these options to automated builds would
produce an unreasonable number of options.
(Each language currently produces about 160 builds,
so for the 3 languages we already produce almost 500 builds!!)

However a build workflow is available on Github to build any option
and you can then download the firmware Hex file from the Github Actions artifacts list.
If you need help with this please open a Github issue.

The stock Dagoma firmware was based on the beta version of Marlin available
when the DiscoVery was first launched (v1.1.0 RC6),
with substantial bespoke functionality added to support the Dagoma hardware functions.

The builds in this repo are based on the very latest Marlin v2,
allowing some of the more advanced functionality available in V2
to be enabled providing more capabilities than the stock Dagoma firmware,
though this is limited by the maximum firmware size supported by the motherboard.
The additional functionality currently enabled includes:

* Support for all Marlin languages
* Probe Offset Wizard - alternative to the Dagoma App to set the z-offset -
  [youtube video](https://www.youtube.com/watch?v=2gRfU26aTDs)
* [Linear Advance](https://marlinfw.org/docs/features/lin_advance.html)
  is enabled as standard with a factor of 0 (= off).
  Changing the K value from the screen or using M900 K (and M500).

There is still a lot of newer functionality available in Marlin v2
that has not been enabled as standard due to lack of testing with the DE200,
and the author would welcome users testing these options and
submitting PRs (with before and after test evidence).

In particular the following features are
available as experimental features using the Single Build workflow,
but not currently enabled for standard builds
because they will need to be tested **and** tuned.

* Bilinear bed-levelling rather than linear bed-levelling as this handles non-flat beds better
  ([as recommended by Marlin](https://marlinfw.org/docs/features/auto_bed_leveling.html))
* [Unified Bed Levelling](https://marlinfw.org/docs/features/unified_bed_leveling.html)
* [Input shaping](https://marlinfw.org/docs/features/input_shaping.html)
* [S-Curve Acceleration](https://github.com/synthetos/TinyG/wiki/Jerk-Controlled-Motion-Explained)
* [Model Predictive Temperature Control](https://marlinfw.org/docs/features/model_predictive_control.html)
* [Junction deviation](https://www.reddit.com/r/3Dprinting/comments/dx8bdb/here_is_why_you_should_disable_junction_deviation/)

The following advanced Marlin features are available for evaluation,
but do not currently have even Single Build support

* [Direct stepping](https://reprap.org/wiki/Direct_Stepping) / [Step Daemon](https://github.com/colinrgodsey/step-daemon)

Memory usage does not appear to be a major issue at present.
The largest current build is the experimental Unified Bed Levelling
which comes in at c. 187k of a maximum 248KB.

The implementation of this version has been designed to be flexible and to allow for both
easy updating as new stock versions of Marlin are released, and
additions of more configurations for publicly available mods such as bltouch.

Discussions inc. feedback, Issues and Pull-Requests are all welcome,
particularly where you have tested the improvements yourself,
and the author is favourable to supporting
any DE200 configuration using commonly available components
other than already supported here.

As an illustration of the information needed to support additional mods,
the reasons that e.g. bltouch has not been included are:

* bltouch connection pins are not standardised
* bltouch mounting positions are not standardised - and so the nozzle-offsets are unknown
* there are no standarised Thingiverse Things for either the mount or for the firmware that
  can be used as the basis for configuration, the closest being a Z122 head + bltouch that does
  not have matching firmware or the nozzle-offsets defined

### DISCLAIMER

At present this is Work in Progress.
Most versions are untested and,
whilst the author has made reasonable efforts to configure it correctly,
***you use these versions at your own risk***.

### Marlin-by-Dagoma vs stock Marlin

A comparison of the Marlin-by-Dagoma stock firmware
(which claims to be (based on) 1.1.0 RC6)
against stock Marlin 1.1.0 RC6 suggests that it was indeed based on this release,
but it was ***VERY*** heavily modified by Dagoma
(probably to add functionality that simply didn't exist at the time).

To analyse each of these changes made by Dagoma
and see whether they were included in later versions of Marlin,
and if so whether they are compatible,
would be a task of massive proportions -
so to create these versions of Marlin-for-DiscoEasy200 firmware
I have assumed that later versions of stock Marlin will work on the DE200
without modification.

The availability of other people's later versions
of stock Marlin for DE200 suggests that it will work fine,
and anecdotal evidence suggests that
the print quality will be significantly better,
presumably due to numerous bugs having been fixed in base Marlin
which were never fixed in Marlin-by-Dagoma.

Therefore as starting point,
we have carefully configured stock Marlin v2.1.x
to have the same configuration settings as the Marlin-by-Dagoma 1.1.0 RC6,
leaving all newer Marlin configuration settings at default.
This delivers all newer functionality that is enabled by default
in Marlin.

In addition, where optional (typically minor) functionality looks like it might be beneficial,
we have enabled that too.


### Detailed functional changes from Dagoma stock firmware

This is unlikely to be a definitive list -
please add to it when you spot something that is different.


The following stock functions have not been configured (because we cannot work out how)
and probably won't work:

* Use of Y end-stop switch to pause the print

If anyone knows or can work out how to make these work, please let us know.

### Untested versions

I created this site because I wanted an up-to-date version of Marlin
for my specific DE200 configuration stock+LCD+english),
and the firmware for this version has been tested.

However unless I get reports for other versions working OK,
I cannot say for certainty that they will work.

In most cases, due to the close simularities,
these other versions should work just fine,
however based on intuition I do wonder whether the following problems
might need to be addressed (feedback requested):

* For trapezoidal Z-screws do we need to keep the Z-steppers energised to prevent the head from descending?
  (By default, z-steppers are de-energised automatically in certain circumstances.)
  In the stock Dagoma firmware for trapezoidal screws, the z-steppers are de-energised in
  exactly the same way as for non-trapezoidal screws, so it should be ok.
  However, if not the fix is not difficult - so let me know.

