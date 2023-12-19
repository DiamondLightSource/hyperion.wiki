### Things left to do
* Ensure the `time_between_x_steps` PV and the period on the panda's `clock1` block are always the same
* Identify and use the smallest working deadtime
* Consider how the run-up distance should change according to the correction distance (see diagram). We don't need to worry about this if the run-up distance is high enough

### Definitions
* Fast grid scan: A grid scan handled primarily by the hardware. For example, when using Hyperion, the software tells the hardware to 'start grid scans' and then waits for a signal telling it when it has finished.
* Slow grid scan: A grid scan handled primarily by the software. For example, if hyperion had to manually change all the PV's through the Ophyd layer, this would be a slow grid scan
* Flyscan: A grid scan where the goniometer moves at a constant velocity through all its rows, and doesn't stop moving upon triggering.

# Triggering diagram
![flyscan drawio(3)](https://github.com/DiamondLightSource/hyperion/assets/122091460/a4771776-ff47-4452-b341-e259be2cba6a)




# Panda sequencer table explanation

# Motion program summary

# How Hyperion sets up the panda using ophyd-async save/load
