Generally, how we generate and present stimuli using the OneLights is as follows:

#  Pre-session
1. Calibrate the OneLight
2. Define a nominal background around which to modulate
3. Define a nominal [[direction|directions]] of modulation
4. Define a temporal profile of modulation / a timeseries of contrast in a direction

Currently, these steps write to, and read from, dictionaries and cache-files. These serve to standardize parameters, to precompute things that don't have to be computed day-of, and to document how the underlying architecture work. Work is in progress to separate the underlying functional architecture generating this, from the dictionary and caching systems.

# Pre-acquisition
5. Correct the direction
6. Create settings (i.e. apply gamma-function)
7. Create starts-stops 

# During acquisition
8. Apply starts-stops

# Post-acquisition
9. Validate corrected direction