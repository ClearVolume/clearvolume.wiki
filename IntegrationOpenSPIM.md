# OpenSPIM integration

## Installation from prepackaged plugin

## Installation from source

### Using Maven

1. clone the source code of the plugin from [the BitBucket repository](https://bitbucket.org/clearvolume/openspim-clearvolume/).
2. change to the `openspim-clearvolume` directory and run `mvn`
3. copy the resulting` SPIMAcquisition-1.0.0-SNAPSHOT.jar` into your µManager plugin directory

### Using IntelliJ

1. clone the source code of the plugin from [the BitBucket repository](https://bitbucket.org/clearvolume/openspim-clearvolume/).
2. open the IntelliJ project file from the `openspim-clearvolume` directory
3. in IntelliJ, edit the 'Run in MM' Run/Debug Configuration and make sure that _Working directory_ points to your µManager installation directory (e.g.`/Applications/MicroManager-1.4` on OS X or `C:\Program Files\MicroManager 1.4\` on Windows)
4. run in the 'Run in MM' configuration, µManager will open. You can run the ClearVolume-flavoured OpenSPIM plugin by clicking _Acquire SPIM image_ in the _Plugins_ menu.


## Usage

## Case studies

See [[OpenSPIMDrosophilaTimelapse]]