This is a simple visual explanation of the calculations in `move_to_start_w_buffer()` and `move_to_end_w_buffer()` in `rotation_scan_plan.py`

![rotation_scan_geom drawio](https://github.com/DiamondLightSource/python-artemis/assets/115003895/f1983742-8622-4419-8df9-42824b65baad)

In order to move at constant speed throughout a scan angle, buffers must be added at the start and end to account for time taken to reach velocity. Additionally, there is a small delay between the fast shutter receiving a trigger and being fully open, when the detector can be triggered. 
