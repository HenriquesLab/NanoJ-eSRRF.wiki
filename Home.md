# NanoJ-eSRRF

## Installation guide
If you're interested in using the NanoJ-eSRRF plugin in Fiji, then the best way to do this is via the Fiji updater:
* In Fiji, go to _Help > Update..._
* Click _Manage Update Sites_ in the bottom left window of the ImageJ Updater window that appears after Fiji is done checking for updates
* In the Manage Update Sites window that appears, tick the boxes next to _NanoJ-Core_ and _NanoJ-eSRRF_ and then press _Close_
* Press _Apply changes_ in the ImageJ Updater window, and then restart Fiji
* You should now have the menu options for _NanoJ-eSRRF_ in your Plugins menu ready to go :)

## Manual

### Main settings - Main reconstruction parameters

<img src="https://github.com/HenriquesLab/NanoJ-eSRRF/blob/master/wiki_files/eSRRF_main_gui.png" alt="drawing" width="500"/>

The main eSRRF plugin will allow you to perform image reconstruction by setting the main parameters, such as the **Radius**, the **Sensitivity**, the **Magnification** and the type(s) of temporal analyses performed.

There are 3 types of temporal analyses:
* **AVG**: temporal average, typically works best for sparse emitter dataset where the sharpening of PSFs via radial symmetry transform is sufficient to produce higher resolution dataset
* **VAR**: temporal variance, corresponding to cross-cumulant of 1st order without temporal offset
* **TAC2**: corresponding to cross-cumulant of 1st order without offset of 1 frame

The **wide-field interpolation** reconstruction will return the interpolated average of the raw stack at the same magnification as the eSRRF reconstructions.

The **vibration correction** can be enabled to correct for any drift over time. This is performed via cross-correlation based on the drift correction performed by NanoJ-Core.

### Main settings - Rolling analysis

eSRRF allows to use long time sequence from live cell data efficiently by performing rolling analysis. The **frame gap** determines the number of frames (in the raw data) which will separate two consecutive eSRRF frames. For instance, a 100 frame eSRRF reconstruction with a frame gap of 50 will use frames 1-100 for the first eSRRF frame, then frames 51-150 for the second eSRRF frame, etc.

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

## Contributing and testing eSRRF

Whether you like the plugin, use it or hate it, if you have some comments, suggestions or feedback, please feel free to add entries to our [issue page](https://github.com/HenriquesLab/NanoJ-eSRRF/issues), and we'll try out best to address these!
