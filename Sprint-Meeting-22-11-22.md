The sprint meeting mostly consisted of discussing tickets

### Ticket discussion
* [Double logging blocked issue](https://github.com/DiamondLightSource/python-artemis/issues/273)
    * Should reproduce the problem.
    * Should message Murray in scicomp about this issue.
* [We agreed that the Point2D and Point3D should be swapped to numpy arrays](https://github.com/DiamondLightSource/python-artemis/issues/348)
* [We agreed that making an ophyd device for the backlight keyence controller, it is better to make a PV to control backlight brightness than do work on something which will be deprecated soon.](https://github.com/DiamondLightSource/python-artemis/issues/317)
* We explored the idea of publishing metrics.
    * [For now David has been working on a prototype for this which stores a log locally, but we could think about using open telemetry to publish](https://github.com/DiamondLightSource/python-artemis/issues/129).
    * We should think about doing this with open telemetry maybe. Dan Fernandes is currently working on something similar.
* [Define what is valid for a rotation scan](https://github.com/DiamondLightSource/python-artemis/issues/376) is in need of review.
    * We should make sure to take into account the max velocity.
* We agreed we need to properly document requirements for rotation scans, we currently are not sure how to call this done.
* We should work on safety in UDC: stopping collection if there is an error.
* We need to know how long analysis in GDA takes. This could be a good first GDA ticket for David: logging how long analysis took.
* Some thought needs to be put into [#375 implement a plan to obtain parameters](https://github.com/DiamondLightSource/python-artemis/issues/375) (including for ispyb) and further separate handlers
    * We need to decide what the parameters datastructure will be first.
    * Then we can go through the parameters GDA sends to Artemis and slowly change things.
* New Issue: it would be cool to generate pixels to microns in Artemis
* Testing this week: we need a nice release number
