# a. Acquiring data suitable for eSRRF

eSRRF is a fluctuation-based super-resolution technique. It requires a burst of images containing fast fluorescence fluctuations from dense emitter images. Typically, a eSRRF acquisition will be based on a high NA objective acquisitions such as TIRF acquisitions, or high resolution spinning disk systems. Laser scanning confocal microscopes (LSCM) are also suitable as long as the frame rate is fast enough to enable the observation of fast fluctuation events. These events can range from a few ms to many 10's of ms, your frame rate needs to be able to capture these events.

Cameras with high uniformity are most suitable such as EMCCD but good quality sCMOS also show a great uniformity. Non-uniformity in background or sensitivity may be even further emphasised in the eSRRF reconstruction.

The number of frames will depend greatly on the dynamics of the event that needs to be studied as well as the dynamic range of the fluctuations in the raw data. But typically, the number of frames ranges from 50 frames to 500 frames. The more frames, the better quality the final reconstruction. We, however, provide a plugin that will estimate the maximum number of frames that can be used before running into issues of motion blur.

The acquisition can be made of short burst of a bunch of frames at regular intervals to acquire time points at specific intervals of time (e.g. 100 frames at 10 ms, so about 1s acquisition every minute)
OR
it can be made of a continuous fast acquisition that can then be analysed in chunks to reconstruct a time lapse (e.g. 10,000 frames at 10ms, which can provide 100 consecutive eSRRF frames made up of 100 frames each).

# b. Estimating the number of frames for reconstruction

The plugin _eSRRF - Estimate number of frames_ can be run on a representative raw dataset to estimate the maximum number of frames that could be used for a single eSRRF reconstruction. This is displayed as the cut-off position in the plugin since it represents the point at which the images become too dissimilar to those at the beginning of the stack. Take note of this value. 

# c. Estimating the optimal reconstruction parameters using the parameter sweep

The parameter sweep plugin _eSRRF - Parameter sweep_ allows you to explore a range of reconstruction parameters to get a sense of how the fidelity and the FRC resolution vary with these. A typical parameter sweep will explore a radius range of 0.5 pixels to 3 pixels and a sensitivity range between 1 and 5. The number of frames can either be fixed to the value estimated in (b) or could also be explored around that value.  

The output of the parameter sweep provides maps of FRC resolution and fidelity across the range of parameters tested. These maps can then be used to calculate the F1 score map using the _eSRRF - Get F1 map from sweep output_ plugin, as a suggested compromise between FRC resolution and fidelity. The maximum of the F1 score map will indicate the optimal parameter set. The different temporal analyses can also be compared using these metrics.

This analysis combined with visual inspection allow the user to take an informed decision on how to perform the reconstruction.


# d. Reconstructing the eSRRF images

Using the estimated parameters for optimal reconstructions as described above, the complete raw datasets can be processed using the main _eSRRF - Analysis_ plugin. This reconstruction can use rolling analysis, 3D reconstruction and direct write to disk for large image files.


## Have fun !