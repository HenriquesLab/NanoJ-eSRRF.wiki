### Advanced parameters - GPU/CPU processing


<img src="https://github.com/HenriquesLab/NanoJ-eSRRF/blob/master/wiki_files/eSRRF_advanced_GUI.png" alt="drawing" width="920"/>

These parameters allow the setting of how the GPU is exploited during the reconstruction. Allowing more resources (large amount of **memory on GPU device** and large **analysis block size**) will speed up the reconstructions but will require a more powerful GPU and/or slow down other ongoing processes on the machine. 

Please note that the plugin has currently been tested on the following configurations:
* MacBook Pro with embedded GPU
* Windows 10 machines with Nvidia GTX 1080, 1060


### Advanced parameters - Write to disk

This option will allow the user to save the reconstructions directly to disk, and therefore saving RAM requirements. This is especially useful for reconstructions of large videos.

### Advanced parameters - 3D eSRRF

3D eSRRF is made possible by the acquisition of multiple planes simultaneously within the sample, such when using **Multi-Focus Microscopy** (MFM), such as the technology developed by Bassam Hajj _et al._, [Whole-cell, multicolor superresolution imaging using volumetric multifocus microscopy](https://www.pnas.org/content/111/49/17480.short).

The reconstruction of such data will require to provide the spacing between planes as well as a calibration file that can be obtained from beads dataset, in order to spatially registering the planes. This can be calculated by one of the Tools plugin within NanoJ-eSRRF.

The method is currently only available for 9 planes (3x3).