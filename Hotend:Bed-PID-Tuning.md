# Hotend / Bed PID Tuning

PID Autotuning support is included in these builds, called either from the Marlin LCD `Configuration`/`Advanced Settings`/`Temperature` menu or using the [`M303` Gcode command](https://marlinfw.org/docs/gcode/M303.html).

Currently, only the standard Dagoma hotend is supported in these builds - the `E3D v6 1,75mm` - however the configuration mechanism is flexible enough to support alternatives in the future if needed.

The DE200 stock PID values for `Kp`, `Ki` and `Kd` were chosen by Dagoma well before PID Autotune was available to determine the best values through analysis rather than manual experimentation, so it was to be expected that autotune values might be wildly different to these.

This wiki page is primarily to document as many test results from various example machines as possible, in order that the build can have standard values that are close to being optimum for all machines.

Each use is, of course free to run PID Autotune on their own machine and then save the values in EEPROM.

## Hotends

### Dagoma stock E3D v6 1.75mm

The Dagoma stock PID values are:
|M/c| Kp | Ki | Kd |
|-|-|-|-|
|Stock|32.48|6.40|41.25|


Here are the results of actual PID Autotune measurements on this hotend:

|M/c| Kp | Ki | Kd |
|-|-|-|-|
|Stock|32.48|6.40|41.25|
|-|-|-|-|
|1|62.8|12.37|79.8|
|1|66.3|13.06|84.2|
|1|64.4|12.69|81.8|
|1|67.0|13.18|85.0|
|1|67.6|13.31|85.9|
|1|62.4|12.09|80.5|
|1|59.8|11.77|75.9|
|1|64.1|12.63|81.4|
|**Mean**|64.3|12.6|81.8|

These are broadly similar to each other but very different from the Dagoma ones,
so it is expected that any values close to these should be substantially better
than the Dagoma ones (which were guessed at before Autotune was available).

The numbers currently used in the build are based on the above and are:

| Kp | Ki | Kd |
|-|-|-|
|64.3|12.6|81.8|

#### Measurement machines
If you add your own measurements to this Wiki, please use a unique M/c id and
add the description of your machine below (Github User name is optional).

|M/c|   User  | Description |
|---|---------|-|
|  1| Sophist-UK | Stock DE200 with LCD, no heated bed |

## Heated Beds
Although this build supports heated beds (in general), and (currently) the Atelier3D heated bed as an option,
the PID values are still the stock Marlin ones which are almost certainly far from optimal.

The author would be grateful for anyone using this build with a heated bed to run the Bed autotune (ideally several times) 
and provide us with the resulting PID `Kp`, `Ki` and `Kd` values after each autotune. Thank you.  