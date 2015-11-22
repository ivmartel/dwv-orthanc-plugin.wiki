## Welcome to the dwv-orthanc-plugin wiki! 

This page is a rough list of notes taken during the creation of this plugin...

***

Orthanc tested version: 0.9.0. See this google group [thread](https://groups.google.com/forum/#!topic/orthanc-users/3UpChXyKCHI) and the DWV issue [#110](https://github.com/ivmartel/dwv/issues/110). The official Orthanc Windows build is 32bits.

***

Some key urls used in the plugin:
 * Get the list of Orthanc instances from [http://localhost:8042/instances](http://localhost:8042/instances)
 * Get the `ID` of the instance from `http://localhost:8042/instances/{instance}`
 * Load it in DWV with the following url: `index.html?input=http://localhost:8042/instances/{OrthancID}/file`

***

Other Notes: [[DebianNotes]]
