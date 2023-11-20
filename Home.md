# NanoJ-eSRRF

## Features of eSRRF

Some of the new features available in eSRRF are as follows:
* improved fidelity of reconstructions
* adaptive reconstruction schemes allowing to explore the compromises between **fidelity** and **resolution**. This is enabled by an integration of our SQUIRREL approach (**[SQUIRREL paper](https://doi.org/10.1038/nmeth.4605)**).
* estimation of the maximum number of frames to use for eSRRF analysis from a dataset, based on SSIM (or optical flow magnitude) calculation
* rolling analysis
* integrated drift correction
* better memory management
* full OpenCL integration
* direct saving to disk for large dataset analysis
* **eSRRF 3D** reconstruction!

## Installation guide

The latest stable version of eSRRF can be directrly obtained from our Fiji update site: 

**https://sites.imagej.net/NanoJ-LiveSRRF/**

Information about update sites can be found [here](https://imagej.net/update-sites/).

Video guide: Installation

[<img alt="Video guide: Installation" width="400px" src="https://github.com/HenriquesLab/NanoJ-eSRRF/blob/master/wiki_files/eSRRF-Guide%20installation_screeshotP.png" />](https://www.youtube.com/watch?v=3Oa2ADEa-qY)

There have been some issues reported with OpenCl and running NanoJ-Squirrel and NanoJ-eSRRF on Windows10/11. You can find an instruction with the temporal fix in the [below](https://github.com/HenriquesLab/NanoJ-eSRRF/wiki#nanoj-esrrf-opencl-issues).

:sparkles: :sparkles: Update November 2023 :sparkles: :sparkles:: 

eSRRF is now also available in **Python** :snake:! You'll find the code and notebooks here: :point_right: [https://github.com/HenriquesLab/NanoPyx](https://github.com/HenriquesLab/NanoPyx)

:sparkles: :sparkles: :sparkles: :sparkles: :sparkles: :sparkles: :sparkles: :sparkles: :sparkles: :sparkles: :sparkles: :sparkles:

## Test datasets
We have published test datasets including eSRRF parameter suggestions on [Zenodo](https://doi.org/10.5281/zenodo.6466472). Download and get started right away!

Video guide: Getting started

[<img alt="Video guide: Getting started" width="400px" src="https://github.com/HenriquesLab/NanoJ-eSRRF/blob/master/wiki_files/eSRRF-Guide getting started_screeshotP.png" />](https://www.youtube.com/watch?v=VScGXvdKoNg))


## How to use eSRRF

Please use the various links on the side bar to the right to learn to use the different functionalities of eSRRF. You will find information about what the parameters are and how to use them.

## Contributing and testing eSRRF

Whether you like the plugin, use it or hate it, if you have some comments, suggestions or feedback, please feel free to add entries to our [issue page](https://github.com/HenriquesLab/NanoJ-eSRRF/issues), and we'll try out best to address these!

## NanoJ-eSRRF OpenCl issues

There have been some issues reported when using NanoJ-eSRRF on Windows 10/11 machines and regarding general OpenCl compatibility. We propose the following temporary fix until we release an updated version: 


* Close Fiji
* Install the OpenCL™ and OpenGL® Compatibility Pack (https://apps.microsoft.com/store/detail/opencl%E2%84%A2-and-opengl%C2%AE-compatibility-pack/9NQPSL29BFFF?hl=en-us&gl=us&activetab=pivot%3Aoverviewtab)

* Either update eSRRF via the update site: https://sites.imagej.net/NanoJ-LiveSRRF
or manually exchange the libraries as described in the following steps:
  * Go to the folder /.../Fiji.app/jars and remove these .jar files:
  1) jogl-all-2.4.0-rc-20211011.jar
  2) jocl-all-2.4.0-rc-20211011.jar
  3) joal-all-2.4.0-rc-20211011.jar
  4) gluegen-rt-2.4.0-rc-20210111.jar
  * Go to:  [https://jogamp.org/deployment/archive/rc/v2.5.0-rc-20230523/jar/](https://jogamp.org/deployment/archive/rc/v2.5.0-rc-20230523/jar/) and download the following files: jogl-all.jar, jocl.jar, joal.jar, gluegen.jar
  * Place these four files in the folder /.../Fiji.app/jars
  * Go to the folder /.../Fiji.app/jars/win64 and remove these .jar files: 
  1) gluegen-rt-2.4.0-rc-20210111-natives-windows-amd64.jar
  2) joal-2.4.0-rc-20210111-natives-windows-amd64.jar
  3) jocl-2.4.0-rc-20210111-natives-windows-amd64.jar
  * Go to:  [https://jogamp.org/deployment/archive/rc/v2.5.0-rc-20230523/jar/](https://jogamp.org/deployment/archive/rc/v2.5.0-rc-20230523/jar/) and download the following files: gluegen-rt-natives-windows-amd64.jar, jocl-natives-windows-amd64.jar, joal-natives-windows-amd64.jar
  * Place these three files in the folder /.../Fiji.app/jars/win64
  * Restart Fiji

Now all NanoJ plugins should work.

If you run eSRRF make sure to have the following settings: Advanced settings > Processing device > Default device
![image](https://github.com/HenriquesLab/NanoJ-eSRRF/assets/75306639/5827552d-12b7-4a9f-9453-253a2531fc91)