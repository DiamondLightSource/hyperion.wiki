# OAV Centring Plan

## Departures from how GDA handles this:
### Filtering
GDA filters out the waveforms which are all 0, finds the widest, then uses the non filtered arrays for finding the rotations orthogonal to the widest rotation. We will only filter out statistical outliers. A full array in use being `[0,...,0]` should be a failure state.