After following the installation instructions, simply type the following on the command line to activate dcapp:

`dcapp file.xml [const=value...]`

where file.xml is a full or partial path to a valid dcapp specfile (see section 4 for more information on dcapp specfiles).  Note that the optional “const=value” constructs may be used as many times as needed to override the value of any constants defined within the specfile.

For instance, if a user wants to run dcapp with a specfile called myspec.xml but overriding the constants “WinWidth” and “WinHeight” with “480” and “640” respectively, the user would type the following command:

`dcapp myspec.xml WinWidth=480 WinHeight=640`

If a user chooses to run in debugging mode, which provides a wealth of debugging information to the console screen, the user may include a “-debug” argument anywhere on the command line after the specfile (file.xml).

Note that on MacOS, an alternative to launching dcapp via the command line is to use dcapp.app, which is automatically built during the “make” step described in section 2.3.  dcapp.app can be launched like any MacOS application (double clicking it, launching it from the Dock, etc.).  It brings up a simple user interface that requests the information described above from the user, then proceeds to launch dcapp accordingly.
