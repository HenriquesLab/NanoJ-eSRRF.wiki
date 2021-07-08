# Acquiring data suitable for eSRRF

eSRRF is a fluctuation-based super-resolution technique. It requires a burst of images containing fast fluorescence fluctuations from dense emitter images. Typically, a eSRRF acquisition will be based on a high NA objective acquisitions such as TIRF acquisitions, or high resolution spinning disk systems. Laser scanning confocal microscopes (LSCM) are also suitable as long as the frame rate is fast enough to enable the observation of fast fluctuation events. These events can range from a few ms to many 10's of ms, your frame rate needs to be able to capture these events.

Cameras with high uniformity are most suitable such as EMCCD but good quality sCMOS also show a great uniformity. Non-uniformity in background or sensitivity may be even further emphasised in the eSRRF reconstruction.

The number of frames will depend greatly on the dynamics of the event that needs to be studied as well as the dynamic range of the fluctuations in the raw data. But typically, the number of frames ranges from 50 frames to 500 frames. The more frames, the better quality the final reconstruction. We, however, provide a plugin that will estimate the maximum number of frames that can be used before running into issues of motion blur.

The acquisition can be made of short burst of a bunch of frames at regular intervals to acquire time points at specific intervals of time (e.g. 100 frames at 10 ms, so about 1s acquisition every minute)
OR
it can be made of a continuous fast acquisition that can then be analysed in chunks to reconstruct a time lapse (e.g. 10,000 frames at 10ms, which can provide 100 consecutive eSRRF frames made up of 100 frames each).

# Estimating the number of frames for reconstruction

The plugin **Estimate number of frames** can be run on a representative raw dataset to estimate the maximum number of frames that could be used for a single eSRRF reconstruction. This is displayed as the cut-off position in the plugin since it represents the point at which the images become too dissimilar to those at the beginning of the stack. Take note of this value. 

# Estimating the optimal reconstruction parameters using the parameter sweep




