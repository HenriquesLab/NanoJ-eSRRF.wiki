<img src="https://github.com/HenriquesLab/NanoJ-eSRRF/blob/master/wiki_files/eSRRF_advanced_GUI.png" alt="drawing" width="920"/>

# GPU processing

These parameters allow the setting of how the GPU is exploited during the reconstruction. Allowing more resources (large amount of **memory on GPU device** and large **analysis block size**) will speed up the reconstructions but will require a more powerful GPU and/or slow down other ongoing processes on the machine. 

Please note that the plugin has currently been tested on the following configurations:
* MacBook Pro with embedded GPU
* Windows 10 machines with Nvidia GTX 1080, 1060


# Write to disk

This option will allow the user to save the reconstructions directly to disk, and therefore saving RAM requirements. This is especially useful for reconstructions of large videos.


The method is currently only available for 9 planes (3x3).