# 1. Base: `OneLightToolbox/OLLibrary`
Deals in:
- primary values
- temporal waveforms
- combine to create a primary waveform
(also settings, starts/stops, and SPDs, and can deal with receptors/receptor contrast)

# 2. Modulations:
Deals in:
- backgrounds: the specific primary basis functions around which we modulate
- directions: the specific primary basis functions to modulate to. Directions can have asymmetric positive and negative arms.
- temporal waveforms: have positive and negative components
- combine to create a modulation

# 2a. Named modulations:
Define types of backgrounds, directions, waveforms, and some parameters for them for convenience.

# 3. Caching:
Store things in files for convenience. Filenaming, directory structure is Approach / Protocol specific.