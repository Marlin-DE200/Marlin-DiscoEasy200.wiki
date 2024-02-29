This page lists the hardware features that are supported by our builds:

* [Dagoma Standard options](#dagoma-standard-options)
* [Community / Third Party Options](#community--3rd-party-options)

## Dagoma standard options

Marlin-DE200/Marlin-DiscoEasy200 has been configured to support 
all Dagoma versions of the DiscoEasy200 including:

* With or without the Dagoma screen (though options without are limited for technical reasons)
* Bicolor
* Extruder+ (with a filament sensor)
* Black thermistor (White is assumed)
* Trapezoidal z-screws
* XL
* English, French & German languages

For these, the starting point for all configuration settings 
were Dagoma's own settings as defined in 
[the Marlin-by-Dagoma repo](https://github.com/dagoma3d/Marlin-By-Dagoma/tree/master/LinuxAddons/Dagoma/conf/serie/E200).
Only a few changes to these settings have been made, 
largely in the light of real experience by the author.

The Release process will pre-build firmware for each (valid) combination of these options - and these can be downloaded from the Releases page.

**DISCLAIMER:** Because testing these builds requires the correct hardware,
the owner of this repo has only tested the Stock+LCD+White-Thermistor version of the firmware.
Since the configurations are additive, 
this does mean that all functionality available 
for this specific configuration has been tested,
however specific functionality for other options
hasn't (yet) been tested,
and you should carefully test it yourself before
deciding to use the build for production printing.

## Community / 3rd Party options

In addition, we have added alternative configurations in each of the major
hardware areas:

* Heated Bed (Atelier3D version)
* Alternative extruders (MX2)
* Alternative heads (Z122 and / or BLtouch)
* Standard MKS Base wiring rather than the Dagoma non-standard approach
* Experimental (for DE200) software features
* Plus support for all other languages Marlin supports 
  (though LCD screen functionality for Japanese and Cyrillic languages
  hasn't been tested and may need tweaking).

The configuration settings for these options have been taken
from various Thingiverse things and Github repos
that purport to support these modifications,
however none of these configurations have been tested.

Builds for these features (in combination with the standard features) 
can be built by Github on demand by running the 
`Build Firmware - Single Variant (build_single)` workflow 
and selecting from the dropdown lists provided.

The configuration and automated build process for this version of Marlin
has been designed to allow other hardware alternatives easily to be added.
Please raise an issue if you have a hardware variant 
that you would like to have supported.

**DISCLAIMER:** Because testing these builds requires the correct hardware,
these configurations have not been tested,
and you should carefully test the additional functionality yourself 
before deciding to use the build for production printing.