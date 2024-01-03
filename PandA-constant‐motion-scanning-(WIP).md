### Things left to do
* Ensure the `time_between_x_steps` PV and the period on the panda's `clock1` block are always the same
* Identify and use the smallest working deadtime
* Consider how the run-up distance should change according to the correction distance (see diagram) We don't need to worry about this if the smargon can get up to speed over the exposure distance
* In the Hyperion layer, check that the `exposure time` and `time between x steps` doesn't result in a speed being calculated which is over the smargon limits of 10mm/s

In the EPICS layer, make sure the `time between x steps` and `x step size` PVs doesn't result in a calculated velocity which is over the smargon's speed limit (~10 mm/s, according to https://www.smaract.com/en/smargon)

### Definitions
* Fly scan: According to the [bluesky documentation](https://blueskyproject.io/bluesky/async.html), a fly scan is a scan which, upon beginning, lets the hardware take control and then waits for a completion message from the hardware. For example, when using Hyperion, the software tells the hardware to 'start grid scans' and then waits for a signal telling it when it has finished.
* Slow grid scan: A grid scan handled primarily by the software. For example, if hyperion had to manually change all the PV's through the Ophyd layer, this would be a slow grid scan
* Constant-motion scan: A grid scan where the goniometer moves at a constant velocity through all its rows, and doesn't stop moving upon triggering.
* Exposure distance: The distance the goniometer moves in the X direction while the detector is being exposed to capture an image
* Run-up distance: The distance in the X direction given to the goniometer to allow for it to get to its desired velocity. The goniometer travels through its run-up distance before and after the trigger points for that row are sent - this ensures a constant velocity when going across rows within the grid.
* Correction distance: The difference in trigger positions between the movement in positive and in negative X. This is needed for the detector to always be exposed over the same spatial region. Numerically, it is the same as the exposure distance
* Safe distance: A value we add onto / takeaway from the final trigger position in the positive / negative X movements. Since encoder counts have a small random fluctuation, this safety barrier ensures that the final trigger point is used _before_ the signal is given to stop sending trigger signals.

# Triggering diagram
Note that the X axis on this diagram can be thought of either in terms of distance or in time, since at constant velocity these only differ by a constant factor.
![flyscan drawio(4)](https://github.com/DiamondLightSource/hyperion/assets/122091460/77e04188-56ce-4451-9394-658eb0bae466)





# Panda sequencer table explanation

# Motion program summary

# How Hyperion sets up the panda using ophyd-async save/load
