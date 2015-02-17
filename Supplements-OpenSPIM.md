
## key points - timelapse

* instant inspection
* PSF inspection
* retrospective inspection of acquired data
* checking whether the embryo is worthwhile
* ask Christopher for some input

## key points - CV -> OpenSPIM

* ClearVolume is easy to integrate in existing software solutions
* behaves well
* possible to integrate it as a window element

## key points -> LeapMotion

* touchless interaction
* useful in settings where you might need to interact with the sample and cannot touch mouse or keyboard


------
 
# OpenSPIM integration


Usually, adding a heavyweight feature, like volume rendering is, to existing microscopy software proves to be rather difficult: Existing interfaces have to be adapted, data has to be synchronised in time to show the correct data in the rendering, the user interface has to be modified. But as ClearVolume takes a completely asynchronous approach, integrating it in the OpenSPIM MicroManager plugin was a matter of a day: architecturally, ClearVolume is designed as a drop-in module, meaning it handles all data, callbacks, etc. on its own, you only need to provide it with the volume data you need to render.

In the OpenSPIM MicroManager plugin, Z stacks are acquired for each timepoint, possibly also from multiple angles. These can be easily delivered to ClearVolume as separate channels, enabling instantaneous inspection by the microscopist in 3D, thereby reducing the possibility of cut-off or otherwise malformed data greatly.

# Leap Motion integration

In lab settings where you might need to interact with your sample but cannot touch a mouse or keyboard - surgical settings come to mind - inspection of produced 3D data can prove difficult. To ameliorate this problem, we have added support for the Leap Motion controller to ClearVolume. The Leap Motion controller is a touchless controller which recognises your hand movements, recording speed, velocity, acceleration and other parameters and forwards them to your computer. This enables the user to interact with 3D data such as volume renderings easily and without touching any surfaces. 

In the current version of ClearVolume, we use the controller to enable the user to rotate the rendering. For the upcoming version, we also plan to allow the user to interact with ClearVolume through actual gestures, like swiping for browsing through different timepoints or views.

# Case Study: Drosophila timelapse

In the design of time-lapse experiments, not only limited to Drosophila, it is of vital importance to check beforehand whether the embryo you are currently using is worthy of a time-lapse acquisition and whether your microscope is setup and calibrated correctly. ClearVolume helps the user in this regard by enabling an instant 3D view of the illumination PSF, e.g. by using fluorescent beads. In the inspection of the embryo, ClearVolume enables you to see the embryo in 3D directly after the acquisition of each Z stack. The user might then decide to proceed with the same embryo for a time-lapse or change it.

SPIM time-lapse acquisitions also consume a considerable amount of hard drive space. The user therefore wants to know whether his multi-gigabyte time-lapse acquisition is worth storing. With its unique timeshifting features, ClearVolume assists the microscopist in this task as well: Instead of having to go through myriads of Z stacks plane-by-plane manually, with ClearVolume you can sift through all the acquired volumes after the acquisition is done and instantly decide whether the data is worth keeping.

In our video 3, we show the setup of a time-lapse experiment with Drosophila in the OpenSPIM MicroManager plugin, and the subsequent timeshifting powered by ClearVolume after the acquisition has been finished.

ClearVolumes remote viewing capabilities also enable the user to monitor the acquisition process while not in front of the acquisition machine. All that is necessary is a standard network connection between both machines. To overdraw a little, the user could oversee his time-lapse experiment while attending a conference overseas.