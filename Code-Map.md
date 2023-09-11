The aim of this page is to provide a general overview map of the codebase so that people new to it can find their way around.

## Top Level

* `deploy` - Folder containing scripts to help deploy Hyperion
* `fake_zocalo` - Folder containing scripts that pretend to be a basic [zocalo](https://github.com/DiamondLightSource/python-zocalo/) for testing Hyperion
* `graylog` - Folder containing scripts for setting up a basic local graylog instance for testing
* [`src`](#srchyperion) - Folder containing all code for `hyperion`

## src/hyperion

This is the location of most of the Hyperion code. Throughout the codebase you will see tests next to the code that they are testing, these will be in folders either listed as `unit tests` or `system tests`. For the purpose of the rest of the map these are ignored and assumed as given. Within Hyperion we have the following areas:

* `device_setup_plans` - These are very small plans that could be reused across different types of experiments
* [`experiment_plans`](#plans) - This is where the bulk of the logic for how to do an experiment lives.
* [`external_interaction`](#external_interactions) - Code to interact with any services outside Hyperion (except EPICS devices, for which Hyperion uses [dodal](https://github.com/DiamondLightSource/dodal)).
* [`parameters`](#parameters) - These are where we define what parameters are passed into Hyperion and used internally.
* `__main__` - The entry point of the program, is responsible for exposing Hyperion so that it can be externally triggered

## Plans
[Bluesky plans](https://nsls-ii.github.io/bluesky/plans.html) are the way that Hyperion constructs the logic of what to do in an experiment. The generic files in here are:
* `__init__` - this lists the plans that are externally visible
* `experiment_registry` - this lists how each plan expects to be called

There are then a number of plans for centring the sample:

* [`flyscan_xray_centre_plan`](#flyscan-xray-centre) - triggers a hardware-based grid scan and moves to the xray centre as returned from `zocalo`
* [`oav_grid_detection_plan`](#oav-grid-detection) - optically calculates a grid for a scan that would cover the whole sample
* [`grid_detect_then_xray_centre_plan`](#grid-detect-then-xray-centre) - performs an [OAV grid detection](#oav-grid-detection) then a [flyscan xray centre](#flyscan_xray_centre_plan)
* [`pin_tip_centring_plan`](#pin-tip-centre) - optically finds the tip of the pin and moves to it
* [`pin_centre_then_xray_centre_plan`](#pin-tip-centre-then-xray-centre) - [optically centres the pin](#pin_tip_centre), then centres using a grid detect and xray centre. Currently this is the main entry point for Hyperion from GDA.

These call each other in the following way:

![Centring Code Map](https://github.com/DiamondLightSource/hyperion/assets/10086797/1f6ac075-764d-47e8-80e4-5477e1e0c65b)

Where `Start preparing for data collection` is defined in the `device_setup_plans` and kicks off long running processes that are needed for xray data collection in the `flyscan_xray_centre` phase.

Finally, there are some standalone plans:

* `stepped_grid_scan_plan` - performs a software-based grid scan
* `optimise_attenuation_plan` - optimises the attenuator based on the fluorescence detector
* `rotation_scan_plan` - performs a rotation scan

### Flyscan Xray Centre
[This plan](https://github.com/DiamondLightSource/hyperion/blob/main/src/hyperion/experiment_plans/flyscan_xray_centre_plan.py) does the following, in roughly this order:
1. Move to desired transmission (and turn off xbpm feedback)
2. Move to omega 0
3. Read hardware values for ispyb (a grid scan entry will be added in the background, see [here](#external-interactions))
4. Setup zebra and motion devices for a grid scan to be done in the motion controller
5. Wait for the Eiger to finish arming or arm the Eiger if it hasn't already been done
6. Run the motion control gridscan
7. Wait for grid scan to end
8. Retrieve the xray centring results from `Zocalo` (which will be gathered in the background see [here](#external-interactions))
9. Move to the centre from these results and move the aperture based on the bounding box of the results
10. Move to 100% transmission (and turn on xbpm feedback)

### OAV Grid Detection
[This plan](https://github.com/DiamondLightSource/hyperion/blob/main/src/hyperion/experiment_plans/oav_grid_detection_plan.py) does the following, in roughly this order:
1. Move to omega 0
2. Calculate the 2D grid size using the edge arrays from the OAV
3. Trigger the OAV device to take snapshots, both with and without the grid
4. Read the snapshot paths (which will be gathered for ispyb in the background, see [here](#external-interactions))
5. Repeat 2-4 for omega 90
6. Return the grid positions

### Grid Detect Then Xray Centre
[This plan](https://github.com/DiamondLightSource/hyperion/blob/main/src/hyperion/experiment_plans/grid_detect_then_xray_centre_plan.py) does the following, in roughly this order:
1. If called standalone - start preparing for data collection
2. Do an [OAV grid detection](#oav-grid-detection)
3. Convert the parameters calculated in 2 into something we can send to flyscan xray centre
5. Move the backlight out, set the aperture to small and wait for the detector to finish moving
6. Do a [flyscan xray centre](#flyscan-xray-centre)

### Pin Tip Centre
[This plan](https://github.com/DiamondLightSource/hyperion/blob/main/src/hyperion/experiment_plans/pin_tip_centring_plan.py) does the following, in roughly this order:
1. Configure the oav for image edge detection
2. If we can't find the tip attempt to move it into view by scanning a few large moves in x
3. Move to the tip
4. Rotate omega by 90
6. Move to the tip again

### Pin Tip Centre then Xray Centre
[This plan](https://github.com/DiamondLightSource/hyperion/blob/main/src/hyperion/experiment_plans/pin_centre_then_xray_centre_plan.py) does the following, in roughly this order:
1. Start preparing for data collection (e.g. arm the detector)
2. Do a [pin tip centre](#pin-tip-centre)
3. Do a [grid detection then xray centre](#grid-detect-then-xray-centre)

## Parameters
TBD

## External Interactions
TBD
