### Things left to do
* Ensure the `time_between_x_steps` PV and the period on the panda's `clock1` block are always the same
* Identify and use the smallest working deadtime
* Consider how the run-up distance should change according to the correction distance (see diagram). We don't need to worry about this if the run-up distance is high enough

### Definitions
* Fly scan: [According to the bluesky documentation](https://blueskyproject.io/bluesky/async.html), a fly scan is a scan which, upon beginning, lets the hardware take control and then waits for a completion message from the hardware. For example, when using Hyperion, the software tells the hardware to 'start grid scans' and then waits for a signal telling it when it has finished.
* Slow grid scan: A grid scan handled primarily by the software. For example, if hyperion had to manually change all the PV's through the Ophyd layer, this would be a slow grid scan
* Constant-motion scan: A grid scan where the goniometer moves at a constant velocity through all its rows, and doesn't stop moving upon triggering.
* Exposure distance:
* Run-up distance:
* Correction distance:
* Safe distance:

# Triggering diagram
Note that the X axis on this diagram can be thought of either in terms of distance or in time, since at constant velocity these only differ by a constant factor.
![flyscan drawio(4)](https://github.com/DiamondLightSource/hyperion/assets/122091460/77e04188-56ce-4451-9394-658eb0bae466)





# Panda sequencer table explanation

# Motion program summary

# How Hyperion sets up the panda using ophyd-async save/load
