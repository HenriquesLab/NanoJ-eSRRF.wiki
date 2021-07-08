# Main reconstruction parameters

The main eSRRF plugin will allow you to perform image reconstruction by setting the main parameters, such as the **Radius**, the **Sensitivity**, the **Magnification** and the type(s) of temporal analyses performed.

There are 3 types of temporal analyses:
* **AVG**: temporal average, typically works best for sparse emitter dataset where the sharpening of PSFs via radial symmetry transform is sufficient to produce higher resolution dataset
* **VAR**: temporal variance, corresponding to cross-cumulant of 1st order without temporal offset
* **TAC2**: corresponding to cross-cumulant of 1st order without offset of 1 frame

The **wide-field interpolation** reconstruction will return the interpolated average of the raw stack at the same magnification as the eSRRF reconstructions.

The **vibration correction** can be enabled to correct for any drift over time. This is performed via cross-correlation based on the drift correction performed by NanoJ-Core.

<img src="https://github.com/HenriquesLab/NanoJ-eSRRF/blob/master/wiki_files/eSRRF_main_gui.png" alt="drawing" width="500"/>


# Rolling analysis

eSRRF allows to use long time sequence from live cell data efficiently by performing rolling analysis. The **frame gap** determines the number of frames (in the raw data) which will separate two consecutive eSRRF frames. For instance, a 100 frame eSRRF reconstruction with a frame gap of 50 will use frames 1-100 for the first eSRRF frame, then frames 51-150 for the second eSRRF frame, etc.
