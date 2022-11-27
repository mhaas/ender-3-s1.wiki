# Introduction

Ender 3 S1 users frequently find that their first layer does not stick properly to their bed, despite their best efforts tramming the bed and invoking the Automatic Bed Leveling (ABL) capabilities of their S1.

A quick search of the web then leads them to find many fellow S1 users with the same problem: the ABL does not work!

This wiki page aims to collect as much information as possible on the following issues:

1. Your first layer does not seem to stick to the print bed, in particular in the front or in the back of the bed
2. The Z offset changes randomly from print to print. One print will come out perfect, the next print will have the nozzle too close to the bed.

Our goal with this wiki:

1. Document the various issues observed with ABL on the Ender 3 S1 and its variants
2. Document (possible) solutions that may help inexperienced and experienced users alike
3. Collect data to understand patterns and root causes

In particular, the data collected here is intended as input for the experts to understand the problem and come up with a fix.

Issues that are **not** relevant here:

* Your ABL probing process does not start or it stops in the middle

## Contributing

Everyone is welcome to contribute their findings, thoughts and experiments to this wiki! All you need is an account on Github.com

This wiki is borne out of discussions on the awesome [Ender 3 discord server](https://discordservers.com/server/475582419861504011). We're happy to see you join us there.

# ABL Refresher

First things first: ABL is not a replacement for bed tramming!

Your printer has four wheels on its print bed. Use the wheels to make sure the print bed is as level as possible before performing using ABL. While ABL can compensate for some tilting of your print bed, there is no reason to make it work harder than necessary. The real strength of the ABL is in compensating for unevenness of your print bed.

While you do the bed tramming using the four wheels, steer clear of any bed tramming wizards using the CRTouch probe. After all, you are here because you may be having problems with the CRTouch probe. Just do it manually.

After you have trammed the bed, you need to tweak the Z offset. The Z offset is the difference in distance between your CRTouch probe hitting the bed and your nozzle hitting the bed. Your printer is using the CRTouch probe as a Z axis endstop: Z=0 is the position where the CRTouch probe touches the bed. Your nozzle needs to go just a little bit lower; that's the Z offset.

The Automatic Bed Leveling (ABL) on the S1 works as follows:

1) The printer moves the CRTouch probe across the print bed to pre-defined points (4x4 on the stock firmware)
2) At each point, the probe is deployed and the distance to the bed is measured
3) The result of this process is a mesh: like a topology map, this describes the valleys and bumps on your printer's bed.
4) The printer applies this mesh during the first layers by moving the Z axis (and thus the nozzle) closer to the bed or away from the bed

This is an example of a 5x5 mesh:

```
-0.09	-0.09	-0.07	0.02	0.05
0.10	0.05	0.00	0.04	0.04
0.04	0.03	-0.03	0.04	0.06
-0.02	-0.06	-0.11	-0.04	-0.02
-0.02	-0.09	-0.18	-0.13	-0.14
```

When [visualized](http://lokspace.eu/3d-printer-auto-bed-leveling-mesh-visualizer/), the mesh looks like this:

<img width="444" alt="Screenshot 2022-11-21 at 08 01 06" src="https://user-images.githubusercontent.com/260872/202985554-ab62f3b0-5205-43ba-8dcb-65d44848363c.png">

A different visualization of the same mesh:

<img width="333" alt="Screenshot 2022-11-21 at 08 06 54" src="https://user-images.githubusercontent.com/260872/202986545-4c63099a-4dc3-4607-baef-0918f5071d89.png">

The matrix only consists of specific points. To determine how to adjust the Z axis movements between points, the printer firmware is applying an interpolation algorithm. This is a simple linear interpolation: half-way between offsets 0.1 and 0.2, the printer will apply a 0.15 offset. [Details of the UBL implementations](https://marlinfw.org/docs/features/unified_bed_leveling.html#bilinear-computation)

Once a mesh for your particular bed exists, you need to ensure that the mesh is applied. Use the [`M420 S1`](https://marlinfw.org/docs/gcode/M420.html) gcode to enable the compensation.

To sum up this section, Automatic Bed Leveling is a two-step process:

1. Generate the mesh by running the bed probing
2. Enable Z axis compensation based on the mesh for your prints

Instead of using the CRTouch probe to generate the mesh, it is possible to generate the mesh manually:

* Generating the mesh [from scratch](https://marlinfw.org/docs/features/unified_bed_leveling.html#ubl-without-a-z-probe) without the CRTouch probe
  * Note that the link above points to the Marlin UBL implementation; other implementations may differ
* Editing a previously probed mesh

This document is concerned with making **Automatic** Bed Leveling work; i.e. using the CRTouch probe.

### Different ABL implementations

Depending on your firmware, different ABL implementations are used.

* Both Creality stock ([source](https://github.com/CrealityOfficial/Ender-3S1/blob/7ea2f46033db0e9229cbb950e74ce569366dfbef/Marlin/Configuration.h#L1523)) and MRiscoC ([source](https://github.com/mriscoc/Ender3V2S1/blob/1c733afd3d533959f6822341fadfc77dc88a9e72/configurations/Ender3S1-F1/Configuration.h#L1877)) use Bilinear Leveling 
   * [Marlin documentation](https://marlinfw.org/docs/features/auto_bed_leveling.html)
   * [G29 gcode documentation](https://marlinfw.org/docs/gcode/G029-abl-bilinear.html)
* MRiscoC UBL variants use UBL 
   * [Marlin documentation for Unified Bed Leveling](https://marlinfw.org/docs/features/unified_bed_leveling.html)
   * [G29 UBL gcode documentation](https://marlinfw.org/docs/gcode/G029-ubl.html)

## Root Causes and Possible Fixes

The causes and fixes for my "I ran the ABL and my first layer does not stick" on the S1 are manifold. Some are mechanical while others may be found in software.

You can work through the following list and see if any of the issues applies to you. If a fix works to you, please let us know on the discord or add a comment here.

### Mechanical

#### General mechanical issues

If your printer is out of true or you have loose wheels, you need to fix this first.

This video is a good start:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=I1mdQ8kd_LY&t=86s
" target="_blank"><img src="http://img.youtube.com/vi/I1mdQ8kd_LY/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>

#### Print bed not clean

Clean your printer's bed.

#### Z axis not level

Your Z axis has two steppers which are connected to a single driver. It is possible that one of the steppers, or rather one of the Z axis lead screws, is offset compared to the other. While this issue should be compensated by the ABL, it is a reasonable thing to check.

##### How to Check

* Measure distance between the X axis extrusion and the base of the printer
* Possible indication: If your bed mesh shows that left/right side of the bed is higher than the other

###### How to Fix

* TODO: Insert Video

#### Probe Not Working

If your probe is broken and does not give repeatable results, the resulting mesh will not be useful.

##### How to Check

* Use the Marlin Probe Repeatability test ([M48](https://marlinfw.org/docs/gcode/M048.html)) or invoke the test from your printer's LCD (on MRiscoC firmware)
* For the CRTouch, the results should be better than TODO

##### How to Fix

* Check mechanics of your printer
* Check that CRTouch probe is mounted correctly and that the screws are not tight
* CRTouch uses an optical sensor: try turning off light sources around the printer and see if results improve
* Some reports on the net (not necessarily for the S1) indicate that using wires with better shielding (e.g. CAT5) has improved results
* Replace the sensor - possibly under warranty

#### Bent Y axis

The Y axis comes bent from the factory on many printers. This is due to overtightening of the four bolts that fix the Y axis extrusion to the chassis during factory assembly.

##### How to check

First approach:

1. Turn off printer
2. Ensure Y axis wheels are tightened correctly
3. Ensure your wheels do not have any flat spots
4. TODO: loosen and retighten screws?
3. Gently roll the bed from front and back multiple times with your hand
4. Feel for any bumps or sticky points when moving the bed

TODO: There was a good reddit comment explaining the approach. Add link.

Second approach:

1. Remove Y axis extrusion Y
1.1 Remove bed from from Y axis extrusion
1.2 Remove 6 screws holding the Y axis extrusion
1.3. Remove Y axis stepper motor
2. Put Y axis on flat surface and check if it is level
3.1. Put a strong light behind the extrusion and check if a bright spot appears where the extrusion meets the flat surface
4. Check the grooves for the wheels
4.1 Feel with your fingers (or measure with a set of calipers) if the grooves where the wheels are riding have no bumps

##### How to fix

If your Y axis is bent or damaged, you have the following options.

###### Replace the Y axis

1. Get a new Y axis
1.1 Creality currently does not sell these (as of 2022-11)
1.1 However, Creality support will send you a new extrusion (warranty)

###### Use a Y=0 offset probe mount

See [below](#y0-offset-probe-mount).

#### Twisted X axis

If your X axis is twisted in itself, the probe will have a different Z offset as the probe moves along the X axis.

[@MauroGil66](https://github.com/andrivet/ADVi3pp/issues/248#issuecomment-675796791) has created this diagram to illustrate the problem:

<img width="444" alt="MauroGil66's illustration of the effects of a warped X axis" src="https://user-images.githubusercontent.com/32619520/90580766-0863da00-e1a0-11ea-9a2c-b92dd0fbbf06.png">

##### How to check

TODO!

* If you see a systematic pattern that the right or left side of the bed is higher/lower than the other?

##### How to fix

1. Straightening the X axis to remove the warp
1.1 Shimming (TODO: video?)
2. Apply software compensation via Marlin's M423 gcode
2.1 Recent Marlin versions add support for X_AXIS_TWIST_COMPENSATION
2.1.1 This needs to be enabled in your firmware build. Currently [NOT enabled in MRiscoC firmware](https://github.com/mriscoc/Ender3V2S1/blob/2f8c9389b86d8468b386bb5b2f28c00de7526816/configurations/Ender3S1-F1/Configuration_adv.h#L1353).
2.1.2 Once enabled, the Marlin [M423 gcode|https://marlinfw.org/docs/gcode/M423.html] or the LCD can be used to adjust the compensation
2.1.3 See [feature PR](https://github.com/MarlinFirmware/Marlin/pull/23238) and [feature request](https://github.com/MarlinFirmware/Marlin/issues/22791) for additional information
2.1.4 TODO: this fix is not verified.
3. Use a Y=0 offset probe mount (see [below](#y0-offset-probe-mount))
 
#### Warped / Kinked Bed

Your bed may be out of true so much that the ABL cannot compensate for it.

##### How to check

* TODO

##### How to fix

* Shimming
* Get replacement bed
* Increase mesh density
* TODO

#### Warped bed mount

The bed mount itself may be warped. However, this should not cause too much trouble - the ABL should be able to compensate for that given that the error will be constant across the range of motion of the bed.

##### How to Check

TODO 

#### How to Fix

TODO

#### Probe not reaching the entire bed

The CRTouch probe is offset from the nozzle. While the nozzle can reach the entire bed, the probe cannot!

TODO: find out default mesh inset

##### How to check

* Are your first layer problems located in an area of the bed where the probe does not reach?
* TODO: document the mesh inset and describe where this problem could be expected

##### How to fix

The general approach to fixing is to increase the size of the mesh. This involves the following:

* Telling the printer how far it can move the X/Y axis without hitting something
* Adjusting the bed size to the maximum (TODO: required)
* Adjusting the mesh inset to the maximum

X axis:

* The X axis can move sufficiently far to the right to ensure good probe coverage on the right side of the bed
* This needs to be enabled:
   - Setting the maximum X axis movement to XXX (TODO - 245 for mhaas)
   - Setting the maximum bed size to 235 (Valdus - is it necessary?)
   - Adjust the mesh inset size (requires MRiscoC firmware or similar)

Y Axis:

* The probe cannot reach the back portion of the bed:
  * The probe sits in front of the nozzle
  * The bed cannot move back far enough to get the probe to the edge of the bed
  * To address this:
    * Get a Y=0 offset probe mount (see [below](#y0-offset-probe-mount))
    * Subsequently adjusting the mesh inset (requires MRiscoC firmware or similar)

* The probe cannot reach the front portion of the bed:
  * TODO: is this an issue with the stock mount? Is this an issue with Y=0 offset mount?
  * If this is an issue: can be addressed by:
    * Adjusting bed size and/or max Y axis reach
    * Subsequently adjusting the mesh inset

#### Y=0 offset probe mount

Moving your CRTouch probe in line with the nozzle helps with a few things:

* Reduce impact of bent Y rail or warped X axis on the resulting mesh
* Increase mesh size to cover more of the bed with the mesh.

To implement this fix, do the following:

* Print a Y=0 offset probe mount
    * [This model](https://www.printables.com/model/259877-ender-s1-sprite-extruder-cr-touch-mount) is a good start
    * Printing in PLA is OK for testing. For long-term reliability, use a filament with better temperature stability, like PETG or ABS
* Mount it on your printer
* Determine the new relationship between probe and nozzle. This is called the XZ offset: how far away from your nozzle is the probe now? Ideally, the Y offset is now 0 or close to 0, but the X offset is still there.
    * See [this video](https://www.youtube.com/watch?v=ShRRTlQGemU) to determine your X and Y offsets
* Apply your X and Y offsets to your firmware.
    * In the MRiscoC firmware, you can use the LCD or the [M851 gcode](https://marlinfw.org/docs/gcode/M851.html)
* Run ABL again to create a new mesh
* Make sure to readjust your Z offset as well

NB: With the new mount linked above, my (mhaas) Y offset is not 0, but rather 1.2mm.

### Software & Configuration

Even with all the mechanical points addressed, ABL may still fail to provide a solid first layer.

There is some evidence that some instances of the ABL issue are indeed caused by software.

First, some users find that using the Klipper firmware solves their ABL problems completely. Note that this is not the case for all users.

Second, some software settings have a marked impact on the mesh: different settings produce different meshes! 

##### Relevant Software Settings

The Marlin firmware offers several settings related to the CRTouch probe:

* Highspeed (HS) Mode
* Multiple Probing (MP)
* Probe Feed Speed

Additionally, there are reports that setting the Z offset to 0 produces completely different meshes than having a non-0 Z offset. See [issue #195 in the MRiscoC firmware repository](https://github.com/mriscoc/Ender3V2S1/issues/195). The main finding in issue #195 is that disabling MULTIPLE_PROBING will produce a correct mesh regardless of the value of the Z offset.

I (mhaas) did several experiments on different combinations of Z offset, HS mode and muliple probing and I can confirm that multiple probing has the biggest impact on the resulting mesh out of these.

Consider the following diagram (Z offset=0, HS mode on, Multiple Probing on and off):
 
<img width="833" alt="Screenshot 2022-11-21 at 21 50 24" src="https://user-images.githubusercontent.com/260872/203156164-87efd193-2a39-4dc9-be12-fcdece266a51.png">

I ran experiments with different settings and then compared the meshes to understand which setting has the biggest impact. You can see the full set of experiments [here](https://github.com/mhaas/s1-ubl-debug/blob/main/mesh.ipynb). Beyond MP, varying the Z offset and MP will also have an impact.

I have not yet concluded my analyis of the existing data and execution of additional experiments. However, one question emerges: why would Multiple Probing lead to vastly different meshes if the CRTouch probe passes the M48 Probe Repeatability Test?

The math to process the multiple probes is a very simple averaging operation implemented in a few lines of code. Where does it go wrong? Sadly, this code is closed source in MRiscoC's firmware.

To move forward with this investigation:

* Run stock Marlin and enable verbose mode and perhaps add additional debug prints to get further insights into the computation happening here.

TODO: further describe what HS mode does.

##### F1 vs F4 CPUs

Earlier S1 models shipped with a STM32 F1 MCU (TODO: add full name). These models seem to be mostly unaffected by ABL issues.

Newer S1 models are now shipping with a STM32 F4 MCU. These models seem to be more prone to ABL issues. But do note that not all F4 boards are affected!

###### The FPU hypothesis

One salient difference between F1 and F4 MCUs is the presence of a FPU in the F4. A bug in the FPU might explain the problems; see also the early Pentium CPUs which were affected by an FPU bug.

To move forward with this hypothesis: can we compile the F4 firmware with a soft FPU implementation?

##### The Z_PROBE_FEEDRATE hypothesis

* Stock Marlin firmware sets Z_PROBE_FEEDRATE_FAST to [4*60](https://github.com/MarlinFirmware/Configurations/blob/503c6df29874ac765dc3aae8ab4f7960b68bdad6/config/examples/Creality/Ender-3%20S1/STM32F1/Configuration.h#L1506) mm/min and the Z DEFAULT_MAX_FEEDRATE to [5mm/s](https://github.com/MarlinFirmware/Configurations/blob/503c6df29874ac765dc3aae8ab4f7960b68bdad6/config/examples/Creality/Ender-3%20S1/STM32F1/Configuration.h#L1182)
* Stock Creality firmware sets Z_PROBE_FEEDRATE_FAST to [8*60](https://github.com/CrealityOfficial/Ender-3S1/blob/7ea2f46033db0e9229cbb950e74ce569366dfbef/Marlin/Configuration.h#L1196) and Z DEFAULT_MAX_FEEDRATE to [5mm/s](https://github.com/CrealityOfficial/Ender-3S1/blob/7ea2f46033db0e9229cbb950e74ce569366dfbef/Marlin/Configuration.h#L886)
* MRiscoC firmware sets Z_PROBE_FEEDRATE_FAST to [16*60](https://github.com/mriscoc/Ender3V2S1/blob/1c733afd3d533959f6822341fadfc77dc88a9e72/configurations/Ender3S1-F4/Configuration.h#L1497) and a Z DEFAULT_MAX_FEEDRATE to [20mm/s](https://github.com/mriscoc/Ender3V2S1/blob/1c733afd3d533959f6822341fadfc77dc88a9e72/configurations/Ender3S1-F4/Configuration.h#L1179)

The Z_PROBE_FEEDRATE_SLOW is defined as `Z_PROBE_FEEDRATE_FAST / 2`.

In case of MRiscoC, the Z_PROBE_FEEDRATE_ is much higher than Marlin or Creality.

The idea of the Z_PROBE_FEEDRATE hypothesis is that the high Z speed influences the results of the probe. This effect does not appear when the M48 probe reliability test is used. Different code paths are used here. The mesh probing code calls `Probe::run_z_probe` which internally adjusts the Z axis at Z_PROBE_FEEDRATE_FAST or Z_PROBE_FEEDRATE_SLOW when executing multiple probes:


```
do_blocking_move_to_z(current_position.z + Z_CLEARANCE_BETWEEN_PROBES, z_probe_fast_mm_s);
```

The M48 code, on the other hand, does not adjust the Z axis and calls the lower-level `Probe::probe_at_point` method.

This would explain why disabling MULTIPLE_PROBING changes the mesh drastically.

To understand the impact of the Z speed, we can get the individual probing results (before averaging) by compiling the firmware with `#define DEBUG_LEVELING_FEATURE` and sending the `M111 32` gcode.

With the debug facilities in place, we run the mesh probing several times for different Z axis speeds (e.g. 60*1m/min, 60*4m/min, 60*16m(min). Grab the serial logs sent by the printer (e.g. by enabling serial logging in Octoprint) for analysis.

With higher Z speeds, I expect that the variance between individual probe results will be higher.

TODO: Does the the CRTouch probe in Highspeed mode cause _additional_ travel due to Z_CLEARANCE_BETWEEN_PROBES? Or is the same for HS on/off?
TODO: Is Z_PROBE_FEEDRATE_FAST only used for Multiple Probing? Or also for Single Probing (as opposed to Z_PROBE_FEEDRATE_SLOW)

Links:

* For the Klipper firmware, [issue #5750](https://github.com/Klipper3d/klipper/issues/5750) states that Z speed has an impact on precision.
  * Note: this does not mean that Marlin is affected by the same issue.

##### The 5V hypothesis

Issue [#13758 on Marlin](https://github.com/MarlinFirmware/Marlin/issues/13758) reports that insufficient power supply to the probe can also result in a bad mesh being generated.

In this report, mostly the outer area of the bed is affected. In these areas, the M48 probe repeatability test failed.

The cause in this were thin wires which led to a voltage drop when the sensor was consuming 100mA during the probe. Using a separate power supply for the probe [fixed the problem in this case](https://github.com/MarlinFirmware/Marlin/issues/13758#issuecomment-485058293).

You may be affected by this issue if:

* Your M48 test fails in the areas where your first layer does not stick

How to fix:

* Improve wiring

##### The EMI hypothesis

[Electromagnetic interference](https://en.wikipedia.org/wiki/Electromagnetic_interference) may cause the probe to return inaccurate results.

Given that the CRTouch generally works fine on the Ender 3 V2 and can be problematic on the S1, the question arises: what are the relevant differences between the V2 and S1? One of the biggest differences is the extruder, which is a completely different design. In particular, the wiring is different: a single ribbon cable is used to transfer both power (including noisy stepper input!) and signal.

The Marlin firmware recognizes the EMI problem and provides options to turn off heaters, fans and steppers during the probe. These settings are intended to decrease EMI and increase probe stability ([code taken from stock Marlin](https://github.com/MarlinFirmware/Configurations/blob/503c6df29874ac765dc3aae8ab4f7960b68bdad6/config/examples/Creality/Ender-3%20S1/STM32F4/Configuration.h#L1593)):

````cpp
/**
 * Enable one or more of the following if probing seems unreliable.
 * Heaters and/or fans can be disabled during probing to minimize electrical
 * noise. A delay can also be added to allow noise and vibration to settle.
 * These options are most useful for the BLTouch probe, but may also improve
 * readings with inductive probes and piezo sensors.
 */
//#define PROBING_HEATERS_OFF       // Turn heaters off when probing
#if ENABLED(PROBING_HEATERS_OFF)
  //#define WAIT_FOR_BED_HEATER     // Wait for bed to heat back up between probes (to improve accuracy)
  //#define WAIT_FOR_HOTEND         // Wait for hotend to heat back up between probes (to improve accuracy & prevent cold extrude)
#endif
#define PROBING_FANS_OFF            // Turn fans off when probing
//#define PROBING_ESTEPPERS_OFF     // Turn all extruder steppers off when probing
//#define PROBING_STEPPERS_OFF      // Turn all steppers off (unless needed to hold position) when probing (including extruders)
#define DELAY_BEFORE_PROBING 200    // (ms) To prevent vibrations from triggering piezo sensors

// Require minimum nozzle and/or bed temperature for probing
//#define PREHEAT_BEFORE_PROBING
#if ENABLED(PREHEAT_BEFORE_PROBING)
  #define PROBING_NOZZLE_TEMP 120   // (°C) Only applies to E0 at this time
  #define PROBING_BED_TEMP     50
#endif
````

MRiscoC already applies some of [these options](https://github.com/mriscoc/Ender3V2S1/blob/1c733afd3d533959f6822341fadfc77dc88a9e72/configurations/Ender3S1-F4/Configuration.h#L1591):

````cpp
#define PROBING_HEATERS_OFF       // Turn heaters off when probing  // MRiscoC Probe stability
#if ENABLED(PROBING_HEATERS_OFF)
  //#define WAIT_FOR_BED_HEATER     // Wait for bed to heat back up between probes (to improve accuracy)
  //#define WAIT_FOR_HOTEND         // Wait for hotend to heat back up between probes (to improve accuracy & prevent cold extrude)
#endif
#define PROBING_FANS_OFF          // Turn fans off when probing  // MRiscoC Turn fans off for avoid vibrations and interference
//#define PROBING_ESTEPPERS_OFF     // Turn all extruder steppers off when probing
//#define PROBING_STEPPERS_OFF      // Turn all steppers off (unless needed to hold position) when probing (including extruders)
#define DELAY_BEFORE_PROBING 200  // (ms) To prevent vibrations from triggering piezo sensors  // MRiscoC Wait for stability

// Require minimum nozzle and/or bed temperature for probing
//#define PREHEAT_BEFORE_PROBING
#if ENABLED(PREHEAT_BEFORE_PROBING)
  #define PROBING_NOZZLE_TEMP 120   // (°C) Only applies to E0 at this time
  #define PROBING_BED_TEMP     50
#endif
````

Do note that the stepper motors are still turned on in MRiscoC's configuration. The E stepper in particular sits right next to the probe. Also the wiring for the X axis stepper partially runs along the big wiring loom which contains the CRTouch wiring.

To understand if EMI is the problem, we can do the following experiment:

1. Create mesh with default MRiscoC firmware
2. Create mesh with modded MRiscoC firmware: `PROBING_ESTEPPERS_OFF`
3. Create mesh with modded MRiscoC firmware: `PROBING_ESTEPPERS_OFF` and `PROBING_STEPPERS_OFF`

For each of these setups, do the following:

1. dump the mesh for further inspection
2. print a first layer test pattern and take a picture for further inspection

[Stefan Nolte (@Snolte1001)](https://github.com/Snolte1001) has done a great investigation on the EMI topic and shared their findings [in a Facebook posting](https://www.facebook.com/groups/602529180853579/posts/816258542813974/?mibextid=HsNCOg) (minor edits by me):

```
- X and E stepper switched off (no holding current, free to rotate) -> quiescent signal of the CR-touch clean
- X stepper switched on -> AC overlay and spikes on probe pin and 5V supply.
- X and E stepper switched on (holding current) -> much more interference...
```

They are experiencing these problems with both the stock Creality board and an SKR replacement board.

If disabling the steppers is not enough, we can take inspiration from Stefan's approach and run separate wires. The challenge here is to connect the new wiring to the mainboard. The Z axis switch can be used here; only the Servo pin remains then. Perhaps the [PWM](https://github.com/CrealityOfficial/Ender-3S1/blob/c9efd59a0aca75468191629dfaffffcc701a0922/Marlin/src/pins/stm32f1/pins_CREALITY_S1.h#L231) pin on the expansion interface can be repurposed as [SERVO0_PIN](https://github.com/CrealityOfficial/Ender-3S1/blob/c9efd59a0aca75468191629dfaffffcc701a0922/Marlin/src/pins/stm32f1/pins_CREALITY_S1.h#L65)

###### Testing

I (mhaas) ran three experiments:

* Baseline
* `PROBING_ESTEPPERS_OFF`
* `PROBING_ESTEPPERS_OFF` and `PROBING_STEPPERS_OFF`

I used a custom version of MRiscoC's firmware with most of my settings preapplied to avoid user error
when applying settings manually. See [Github](https://github.com/mhaas/Ender3V2S1/pull/3) for changes. Most changes stem come from importing the S1 F4 UBL config.

For each experiment, I performed the following steps:

* Flash firmware
* Reset to default, save config, load config
* Set Z offset with bed at 60C
* Tram manually at 4 positions over bed leveling screws
* Set Z offset to 0
* Run bed level & dump mesh: three times
* Set Z offset again
* Print base layer test
* Babystep Z offset while print is running

In the first builds and experiments, I had also included `M111 S32` and `DEBUG_LEVELING_FEATURE`, but I incorrectly believed this was contributing to some instability. In the end, it turned out that this was caused by Octoprint interfering with the printer. I have not analysed the debug output.


####### Baseline

See my `s1-baseline` branch](https://github.com/mhaas/Ender3V2S1/tree/s1-baseline) for the exact settings.

Result:

![image](https://user-images.githubusercontent.com/260872/204148551-f6340b0d-839a-44b2-8838-237fa1e5b0c7.png)

![image](https://user-images.githubusercontent.com/260872/204148565-0c6e9dda-6c2f-4589-9af5-44b9563ab2bf.png)

First mesh:

```
-0.03	-0.10	-0.18	-0.14	-0.01
0.06	-0.00	-0.09	-0.09	0.01
0.12	0.05	-0.04	-0.04	0.09
-0.04	-0.04	-0.08	-0.00	0.18
-0.10	-0.12	-0.19	-0.14	0.02
```

Second mesh:

```
-0.06	-0.12	-0.20	-0.16	-0.09
0.04	-0.02	-0.10	-0.10	-0.06
0.09	0.04	-0.06	-0.05	0.02
-0.05	-0.05	-0.10	-0.04	0.09
-0.05	-0.13	-0.20	-0.15	-0.02
```

Third mesh:

```
-0.04	-0.11	-0.19	-0.16	-0.09
0.04	-0.02	-0.09	-0.09	-0.05
0.09	0.04	-0.04	-0.04	0.02
-0.04	-0.05	-0.09	-0.04	0.08
-0.04	-0.12	-0.19	-0.14	0.00
```

####### `PROBING_ESTEPPERS_OFF`

Changes to baseline - see [Github](https://github.com/mhaas/Ender3V2S1/pull/1).

![image](https://user-images.githubusercontent.com/260872/204148683-ad714ab5-140f-4964-94f3-30b5da8bf3d6.png)

![image](https://user-images.githubusercontent.com/260872/204148691-33d88d8c-f9ec-4d64-8a4e-619855430f62.png)

First mesh:

```
-0.16	-0.15	-0.16	-0.07	0.07
-0.05	-0.07	-0.09	-0.04	0.05
0.04	0.01	-0.05	-0.02	0.06
-0.06	-0.09	-0.12	-0.05	0.06
-0.06	-0.16	-0.20	-0.17	-0.04
```

Second mesh:

```
-0.15	-0.14	-0.16	-0.06	0.07
-0.06	-0.06	-0.08	-0.03	0.06
0.05	0.02	-0.04	-0.02	0.07
-0.06	-0.08	-0.11	-0.05	0.07
-0.06	-0.15	-0.19	-0.16	-0.02
```

Third mesh:

```
-0.15	-0.15	-0.16	-0.07	0.06
-0.07	-0.08	-0.09	-0.04	0.06
0.04	0.01	-0.04	-0.02	0.06
-0.07	-0.08	-0.11	-0.06	0.05
-0.07	-0.16	-0.18	-0.17	-0.02
```

####### `PROBING_ESTEPPERS_OFF` and `PROBING_STEPPERS_OFF`

Changes to `PROBING_ESTEPPERS_OFF` - see [Github](https://github.com/mhaas/Ender3V2S1/pull/2)

![image](https://user-images.githubusercontent.com/260872/204148922-d1184bd4-a8e7-463b-b59f-48cbd4e40f2e.png)

![image](https://user-images.githubusercontent.com/260872/204148936-705a2ec5-c867-47e9-ab99-e60c74747e99.png)

First mesh:

```
-0.09	-0.13	-0.16	-0.10	-0.01
-0.03	-0.05	-0.09	-0.06	0.02
0.07	0.04	-0.03	-0.03	0.05
-0.01	-0.04	-0.09	-0.06	0.02
-0.01	-0.11	-0.15	-0.13	0.02
```

Second mesh:

```
-0.08	-0.12	-0.15	-0.10	-0.00
-0.01	-0.04	-0.08	-0.05	0.03
0.09	0.06	-0.02	-0.02	0.06
0.00	-0.02	-0.09	-0.05	0.04
0.00	-0.10	-0.13	-0.11	0.03
```

Third mesh:

```
-0.08	-0.13	-0.16	-0.10	-0.01
-0.02	-0.05	-0.09	-0.06	0.02
0.07	0.04	-0.03	-0.03	0.05
-0.01	-0.04	-0.10	-0.06	0.02
-0.01	-0.11	-0.15	-0.13	0.01
```


## Case Studies

### mhaas

* Refurbished S1 with the F4 board
* ABL mostly works OK with the following settings:
  * Multiple Probing disabled
  * HS mode disabled
  * Probe feed rate set to 240
  * Z offset set to 0 during probing

### Valdus

* S1 with F1 board
* Working perfectly fine

### Kinofaya

### Zilf

## Links

### Workarounds

* [FUEL4EP's settings of Cura 4 presets and ABL workarounds](https://github.com/FUEL4EP/Creality_Ender_3_S1_Pro)
    * According to this document, the XY probe offset on the stock firmware is wrong.
    * According to [Creality's sources on Github](https://github.com/CrealityOfficial/Ender-3S1/blob/7ea2f46033db0e9229cbb950e74ce569366dfbef/Marlin/Configuration.h#L1182), the XY probe offsets should be correct

### Problem reports around the web

#### To Investigate

* https://www.youtube.com/watch?v=vwIFw3IJ3cU


