# LabVIEW integration

-----PLEASE BE PATIENT AS WE UPDATE TEH WIKI TO THE LATEST VERSION -----

The C/C++ bindings provide the ideal fundation for integration with LabVIEW.

### How to get the ClearVolume & LabVIEW bindings (easy way)

If you don't want to build ClearVolume and its LabVIEW bindings yourself, you can use instead our ready-to-use binaries. Keep in mind that ClearVolume is actively developped and improved practically on a daily basis. So the latest features and bug fixes are unlikely to be available in the pre-built package on the [http://bitbucket.org/clearvolume/clearvolume/downloads](download page).

If instead you feel more ambitious, you can build the project using Gradle:


### How to build and test the ClearVolume LabVIEW library:

First make sure to satisfy all requirements listed in the main project page.
this includes installing Java 8, VisualStudio, CUDA, and Gradle.

* Go to the project folder root and run:

     build.bat
  
  This will build both the Java and native code - the cvlib native library. The cvlib native library for windows is generated in the build folder: .build/cvlib/

* Make sure that your JAVA_HOME environment variable points to the java folder (this should be done automatically by the Java windows installer, but check if it is correct).

* Test the library by executing the test program:

    ./build/cvlib/cvlib_test.exe
    
If everything went fine you should see a window poping up with some test volume rendered.

* The labview library and test project and VI are copied into the folder:

	./build/labview/
	
  This contains

### Library files overview:

The native library consist of the following files:

1. lvcvlib folder -> labview library with ClearVolume VIs, and cvlib C/C++ bindings packaged together.
2. test.lvproj -> LabVIEW project for test VI,
3. test.vi -> test VI,
4. ClearVolume.jar -> ClearVolume Java code used by the library

Typically you only really need your own LabVIEW project code, the lvcvlib folder, and ClearVolume.jar ClearVolume java library.

### API concepts:

The ClearVolume LabVIEW API simply mirrors the C/C++ API. The LabVIEW library and VIS were automatically generated using the LabVIEW wizard for interfacing with native libraries. For access to the latest bleeding edge code, we recommend advanced users to regenerate the LabVIEW VIs themselves from the C/C++ bindings.


### Test VI:

As indicated above, we provide a test VI (test.vi file). An image is worth thousands of words - below is a screenshot of this VI:

![Smaller icon](wiki/images/ClearVolumeLabVIEWTestVI.png "test VI")

As said before the LabVIEW VIs mirror the functions defined in the cvlib.h header file of the C/C++ bindings.
In this example we first initialise the library by providing the path to the ClearVolume.jar file. Next, we create an in-process renderer and server. Next we send data to both the in-process renderer and server until the user stops the loop. Finally, we close both the in-process renderer and server as well as the ClearVolume library itself.
