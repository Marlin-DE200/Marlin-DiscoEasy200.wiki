One important aspect of achieving good quality prints 
is having a stable temperature for the hotend,
especially as filament is pushed through the hotend
taking heat out in order to melt it.

If you have an LCD, you can easily make a subjective assessment 
of how good your current temperature control settings are
by watching the temperature as the hotend heats and see:

* Whether it goes over the target temperature before settling down;
* How long it takes to stabilise after getting to (say) 5C less than the target temperature.

The later versions of Marlin have three alternative
algorithms you can choose to control the temperature
of the hotend (and of the bed if you have a heated bed):

* [Bang-Bang](#bang-bang)
* [PID (Proportional–Integral–Derivative)](#pid-proportionalintegralderivative)
* [MPC (Model Predictive Control)](#mpc-model-predictive-control)

Because MPC has been shown in practice to result 
in better (and faster) temperature stability,
this is now standard in all our firmware variants. 
You can, however, select PID as an experimental variant
in manually initiated builds
in order to revert to PID for hotend temperature control.

In addition this page covers:

* [Initial temperature stability](#initial-temperature-stability)
* [PID for Heated beds](#pid-for-heated-beds)

## Bang-Bang

We are not going to say much about BangBang control, 
except that it is a very simple, blunt method 
of controlling the hotend temperature,
turning on the heater when below temperature,
and turning it off when above temperature,
typically checking whether to change the heater state
only every 5 seconds.

Because this is such a crude approach, 
this does not lead to stable temperatures.

## PID (Proportional–Integral–Derivative)

PID was the standard means of controlling temperature
when the Dagoma version of Marlin was published,
so that was what they used.

PID allows the amount of heating to be varied up and down
(rather than just on or off),
and essentially the amount of heating is adjusted depending
upon the difference in temperature between the actual and target values.

PID control relies on defining three constants 
(Kp, Ki and Kd) which vary depending on the head hardware,
and these are built into the firmware as part of the configuration.
At the time that Dagoma created the DE200 firmware,
the only real means of defining these was by trial-and-error
(or in other words, the Dagoma values were an educated guess),
and although you could change  them using the menus 
(or the [`M301` Gcode command](https://marlinfw.org/docs/gcode/M301.html))
how would anyone know what might be better values without
a lot of time-consuming experimentation.

However, in more recent versions of Marlin, 
PID autotuning allows these three constants to be calculated
as a result of an automated and repeated cycle of heating and cooling.
This PID Autotuning support is included as standard in our PID experimental builds, 
and it can be run either from the Marlin LCD menus
(`Configuration`/`Advanced Settings`/`Temperature`) 

or using the [`M303` Gcode command](https://marlinfw.org/docs/gcode/M303.html).

For the stock Dagoma E3D v6 hotend, we have run these calibrations multiple times
(as shown below) and these values are included in the standard PID experimental builds
(replacing the Dagoma stock values).

### PID values for Dagoma stock hotend (E3D v6, 1.75mm)

Currently, the only hotend supported by our builds 
is the standard Dagoma E3D v6 hotend.

As previously stated, the PID values for `Kp`, `Ki` and `Kd` 
in the Dagoma builds were estimates and almost all
enthusiast alternative versions of Marlin continue to use these same values.

However, when I started to test these builds 
and ran PID Autotune on my own DE200, 
I found that the values calculated 
were substantially different from those defined by Dagoma,
and our builds now use these calculated values as default
rather than the Dagoma ones.

Better values might be possible 
based on measurements taken
from a spread of machines,
and the primary purpose of this page 
is to document the measurements 
and the consequent defaults used in our builds.

And so other users of our builds are encouraged 
to run autotune and to contribute their measurements here
in order to give us a better statistical base.

The Dagoma stock PID values are:
|M/c| Kp | Ki | Kd |
|-|-|-|-|
|Stock|32.48|6.40|41.25|

Here are the results of actual PID Autotune measurements on this hotend:

|M/c| Kp | Ki | Kd |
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
If you add your own PID Autotune measurements to this Wiki, 
please use a unique M/c id and
add the description of your machine below 
(Github User name is optional).

|M/c|   User  | Description |
|---|---------|-|
|  1| Sophist-UK | Stock DE200 with LCD, no heated bed |

## MPC (Model Predictive Control)

The PID algorithm is a reactive one,
running entirely separately from the "planner" process 
that decides how to move the head and extrude filament,
responding to the change of temperature caused by extrusion
only **after** such a change happens. 

[Model Predictive Temperature Control](https://marlinfw.org/docs/features/model_predictive_control.html)
is an alternative algorithm 
that runs as an integral part of the "planner" process,
and which tries to predict **and compensate in advance**
for the changes in temperature as filament is extruded.
By planning this in advance, 
the temperature can be kept constant 
as the filament is extruded.

MPC uses different constants to control the algorithm:

* Heater Power (30W for the E3D v6 1.75mm)
* Block heat capacity - 
  a measure of how much energy 
  it takes to heat the hotend by 1 degree
* Sensor responsiveness - 
  essentially how quickly the heat from the heater element 
  spreads across the hotend block to the thermistor sensor
* Background heat loss coefficient - 
  how much energy is lost to the room air due to the hotend fan
  (that stops the hot-end from melting the head)
  and optionally due to the part cooling fan
* Filament heat capacity - 
  the energy used to melt 1mm of filament.
  This (obviously) depends on the filament type
  (PLA, ABS, PETG, Nylon - PLA and PETG varying the most),
  and to a much lesser extent by manufacturer,
  but by all accounts most users stick to a single filament type, 
  and the most common material is PLA.

Dagoma have not provided values for these.

Fortunately, Marlin also has an MPC Autotune 
that can be used to assess these values tweak the firmware defaults. 
Here are the similar results from this testing,
with these values used in the standard MPC firmware builds.

### MPC values for Dagoma stock hotend (E3D v6, 1.75mm)

The Marlin stock MPC values are:
|M/c| Power | Block | Sensor | Ambient | Amb+Fan | Filam | 
|-|-|-|-|-|-|-|
|Stock|30.0|16.7|0.22|0.068|0.097|0.0056|

Here are the results of actual PID Autotune measurements on this hotend:

|M/c| Power | Block | Sensor | Ambient | Amb+Fan | Comments |
|-|-|-|-|-|-|-|
|1|30.0|11.8|0.180|0.091|0.103|From room temp
|1|30.0|11.9|0.206|0.091|0.105|From warm
|1|30.0|11.9|0.215|0.092|0.106|From hottish
|1|30.0|11.7|0.215|0.092|0.106|From room temp

These are broadly similar to each other.

The numbers currently used in the build are based on the above and are:

|M/c| Power | Block | Sensor | Ambient | Amb+Fan |
|-|-|-|-|-|-|
|Final|30.0|11.7|0.215|0.092|0.106|

#### Measurement machines
If you add your own MPC Autotune measurements to this Wiki, 
please use a unique M/c id and
add the description of your machine below 
(Github User name is optional).

|M/c|   User  | Description |
|---|---------|-|
|  1| Sophist-UK | Stock DE200 with LCD, no heated bed |

## Initial Temperature Stability

When heating to the target temperature(s) at the start of a print,
the [`M109` Gcode command](https://marlinfw.org/docs/gcode/M109.html)
waits for the target temperature to be stable and there are three
values defined in firmware for this:

* Hysteresis - the area around the target temperature
  to start monitoring.
* Window - a smaller area around the target temperature
  within which the temperature is considered correct.
  With an expectancy that temperatures will become
  more stable during the Residency Period,
  this effectively gives an early start to the stability period.
* Residency time - the amount of time that the head is
  consistently within the window
  before the temperature is considered stable.

Obviously the better the temperature control 
(PID vs. MPC, accuracies of the PID/MPC constants)
the smaller / shorter these values can be.

At present the Hysteresis and Windows are set to the Dagoma values, 
but based on improved PID constants, 
the Residency Time has been reduced from 15s to 10s.

There may be scope for further improvements in the future.

## PID for Heated Beds

Heated beds only support Bang-Bang and PID algorithms
(because there is no need to predict heat used to melt filament).

Although this build supports heated beds (in general), 
and (currently) the Atelier3D heated bed as an option,
the PID values are still the stock Marlin ones 
which are almost certainly far from optimal.

PID values will not only vary based on the bed heater,
but also on the bed material,
so unless the entire heated bed is bought as a unit/kit,
values will vary significantly.

Dagoma have some Heated Bed PID values for the DiscoUltimate build,
and these have been used as a starting point in these builds
pending some real measurements.

Fortunately there is a PID Autotune for Heated Beds
(in addition to the hotend PID Autotune), 
and this can also be run either from the LCD menus or
using the [`M303 E-1` Gcode command](https://marlinfw.org/docs/gcode/M303.html).

The author would be grateful for anyone using this build with a heated bed 
to run the Bed PID autotune (ideally several times) 
and provide us with the resulting PID `Kp`, `Ki` and `Kd` values from each autotune. 

Once we have these, we can then optimise the default values accordingly.
