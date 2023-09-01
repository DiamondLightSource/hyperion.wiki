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

* [`flyscan_xray_centre_plan`](#flyscan_xray_centre) - triggers a hardware-based grid scan and moves to the xray centre as returned from `zocalo`
* [`oav_grid_detection_plan`](#oav_grid_detection) - optically calculates a grid for a scan that would cover the whole sample
* `grid_detect_then_xray_centre_plan` - performs an [OAV grid detection](#oav_grid_detection) then a [flyscan xray centre](#flyscan_xray_centre_plan)
* [`pin_tip_centring_plan`](#pin_tip_centre) - optically finds the tip of the pin and moves to it
* [`pin_centre_then_xray_centre_plan`](#pin_tip_centre_then_xray_centre) - [optically centres the pin](#pin_tip_centre), then centres using a grid detect and xray centre. Currently this is the main entry point for Hyperion from GDA.

These call each other in the following way:

![Centring Code Map](https://github.com/DiamondLightSource/hyperion/assets/10086797/1f6ac075-764d-47e8-80e4-5477e1e0c65b)

Where `Start preparing for data collection` is defined in the `device_setup_plans` and kicks off long running processes that are needed for xray data collection in the `flyscan_xray_centre` phase.

Finally, there are some standalone plans:

* `stepped_grid_scan_plan` - performs a software-based grid scan
* `optimise_attenuation_plan` - optimises the attenuator based on the fluorescence detector
* `rotation_scan_plan` - performs a rotation scan

## Pin tip Centre then Xray Centre

### Flyscan Xray Centre


## Parameters

## External Interactions
