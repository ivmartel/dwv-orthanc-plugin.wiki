#Welcome to the DwvExplorer wiki! 

Build requirements
------------------
 * python ([2.7.8](https://www.python.org/download/releases/2.7.8/)),
 * CMake ([2.8.12](http://www.cmake.org/download/) or higher),
 * a C++ compiler.
 
Build instructions
------------------
 * Checkout the Orthanc source code on [sourceforge](https://sourceforge.net/projects/orthancserver/files),
 * Checkout the DwvExplorer plugin source code (git clone or [download zip](https://github.com/ivmartel/DwvExplorer/archive/master.zip)),
 * Point CMake to the `DwvExplorer` folder and choose a build folder,
 * Run `Configure` in CMake,
 * Set the path to the Orthanc sources in the CMake `ORTHANC_DIR` variable,
 * Run `Generate` in CMake,
 * Compile with your favourite compiler.

Orthanc configuration
---------------------
Just add the path to the `DwvExplorer` shared library (built or from its [releases](https://github.com/ivmartel/DwvExplorer/releases)) in the *"Plugins"* section of an Orthanc [configuration file](https://code.google.com/p/orthanc/wiki/OrthancConfiguration). 

Launch Orthanc with the configuration file as input (for example `Orthanc ./Configuration.json`) and browse to the Orthanc explorer (default at [http://localhost:8042/app/explorer.html#](http://localhost:8042/plugin-dwv/explorer.html#)). At instance and series level, a preview button allows to launch dwv.

