### 2.1 Mandatory Prerequisites

dcapp is designed to run on MacOS and Linux-based machines. Building dcapp requires a compiler that can accommodate the C++11 programming language. For all of the packages described hereafter, be sure to get “development” versions that include header files. These packages must be installed before building or running dcapp:

* OpenGL
* libxml2
* FreeType2

**OpenGL** is a standard environment for developing portable, interactive 2D and 3D graphics applications. It is a standard package on most MacOS and Linux installations, but it can be accessed at http://www.opengl.org if needed.

**libxml2** is an XML file parser that is a standard package on most MacOS and Linux installations, but it can be accessed at http://xmlsoft.org if needed.

**FreeType2** is a freely available software library for rendering fonts. It is capable of producing high-quality output (glyph images) of most vector and bitmap font formats. It is a standard package on most MacOS and Linux installations, but it can be accessed at http://www.freetype.org if needed.

### 2.2 Optional Prerequisites

If the user wants to use JPEG images in a dcapp display, then they should install either libjpeg or libjpeg-turbo prior to building dcapp.  dcapp will build just fine without one of these packages, but it won’t be able to process JPEG images unless one of the packages is properly installed.

Much of the PixelStream functionality associated with the MJPEG and VSM protocols is built upon curl.  If the user needs this functionality, then they should install curl prior to building dcapp.  dcapp will build without curl, but most of the MJPEG and VSM PixelStream capabilities will be unavailable to the user unless curl is properly installed.

If dcapp is to be run in conjunction with a Trick simulation, then the trick-gte command (or the gte command for Trick version 15 and earlier) must be accessible via the command line for dcapp to build correctly.  Also, a stand-alone version of trick_comm must be successfully built prior to building dcapp.  trick_comm is a Trick library that provides an interface to a Trick simulation via the Trick variable server.  Note that some older versions of Trick do not automatically build the stand-alone version of trick_comm.  If this is the case, install Trick, cd to ${TRICK_HOME}, and type “make stand_alone”.  Note that dcapp should work well with any Trick release numbered 10.2 or higher.

dcapp can be configured to monitor hardware inputs (dials, switches, etc.) via a controller area network (CAN) bus.  CAN is a serial bus protocol used to connect individual systems and sensors over a single- or dual-wire networked data bus.  Be sure that the CAN bus software is appropriately built and that the CANBUS_HOME environment variable is set to the directory containing the necessary header and library files.

dcapp can also monitor hardware inputs via a Hagstrom device.  This requires the IDF package to be properly built and for the IDF_HOME environment variable to be set.  If IDF_HOME isn’t set, then dcapp will look for the IDF package at the same level in the directory tree as the dcapp package.  If it still can’t find IDF, then IDF functionality will not be available to the user.


### 2.3 Building

Extract the dcapp package if necessary, cd to the top level of the package, and type “make”.  This should build the dcapp executable within the dcapp.app/Contents/${OSSPEC} subdirectory, where OSSPEC is defined by the returned value of “dcapp.app/Contents/dcapp-config --osspec”.  On MacOS systems, OSSPEC is “MacOS”.  On other systems, it is typically set to a combination of `uname -s` (converted to lower case) followed by an underscore (“_”) followed by `uname -m` (for instance, “linux_x86_64”).  You should then add the returned value of “dcapp.app/Contents/dcapp-config --exepath” to your $PATH environment variable if you intend to launch dcapp from the command line.