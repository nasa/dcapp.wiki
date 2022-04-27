### 5.1 Color Format Specification

When specifying color formats for any dcapp display elements, the following format must be used:

red_level green_level blue_level alpha_level

where each level is expressed as a number between 0 (full off) and 1 (full on).  Note that if alpha_level isn’t specified, dcapp assumes a value of 1 (fully opaque).  Examples may include:  black specified as “0 0 0”, white specified as “1 1 1”, blue specified as “0 0 1”, grey specified as “0.5 0.5 0.5”, etc.

### 5.2 Origin Specification

The origin attributes (OriginX and OriginY) specify which side of the current region to establish as the base for X and Y.  For instance, if a user wants a primitive 10 units from the left, they would set OriginX to “Left” and X to “10”.  Likewise, if they want a primitive 10 units from the right, they would set OriginX to “Right” and X to “10”.  Options for OriginX are “Left” and “Right”.  Options for OriginY are “Bottom” and “Top”.  If a user doesn’t specify an origin, “Left” and “Bottom” are used as default values.

### 5.3 Alignment Specification

The alignment attributes (HorizontalAlign and VerticalAlign) specify the direction in which a primitive is rendered with respect to the specified X and Y values.  Options for HorizontalAlign are “Left”, “Center”, and “Right”.  Options for VerticalAlign are “Bottom”, “Middle”, and “Top”.  If a user doesn’t specify alignment, “Left” and “Bottom” are used as default values.

### 5.4 Graphic File Formats

dcapp can currently handle graphic files in TARGA (.tga) and bitmap (.bmp) formats.  TARGA files should be saved uncompressed with a “bottom left” origin.  Bitmap files should be saved in 24-bit format, although files saved in other valid bitmap formats may work.  dcapp also handles JPEG (.jpg or .jpeg) formats IF the user has installed libjpeg (or libjpeg-turbo) on their computer.

Additionally, dcapp supports precompressed texture files using S3 Texture Compression (.s3tc). The file is required to have a 64 byte header followed by the raw binary data. The header consists of a uint32_t format (macro standard defined by OpenGL), int32_t n level, uint32_t width, uint32_t height, uint32_t size in bytes of the texture, and 44 bytes of padding. DXTn is supported on all modern GPUs and both Linux/MacOS, but other formats have not been verified.

### 5.5 Display Logic File

While dcapp sets the value of its variables automatically based upon user specifications provided within the XML specfile, it also provides the capability for a user to modify those variables using custom C++ software.  This is useful if the user wants the display to operate in non-standard or complex ways.  To facilitate this, dcapp provides a command-line tool called dcapp_genheader, which is activated with the following syntax:

`dcapp_genheader file.xml [output_file]`

where file.xml is a full or partial path to a valid dcapp specfile and output_file is the name of the C++ header file to be created (the default value is “dcapp.h”).  This tool mines the specfile, finds all of the dcapp variables, and provides them to the user as pointers (double *, int *, or std::string *, depending upon how they’re defined in the specfile) in output_file.

From there, the user may create one or more C++ files to manipulate these variables.  The user must #include output_file in the C++ files and include C++ logic within one of these three “void” routines:

* DisplayInit
* DisplayLogic
* DisplayClose

Note that these routines do not accept arguments, and the user need only include the ones that are needed for their logic.  DisplayInit is executed once at dcapp startup and DisplayClose is executed once at dcapp shutdown.  DisplayLogic is executed whenever dcapp senses that a display should be updated, which includes a keyboard or mouse event, a variable update, etc.

Once the user creates the logic files, they should be compiled into a shared object.  Doing so can differ per operating system but typically looks something like:

`c++ -fPIC -shared mylogic.cc -o mylogic.so`

From there, the user instructs dcapp to use this customized logic by using the DisplayLogic element (see section 4.3.3) within the specfile.

### 5.6 Element Values

#### 5.6.1 Constants

A constant is a value that is set at pre-processor time when the XML specfile is initially processed.  It does not change while dcapp is executing.  Note, however, that the user may reassign a Constant to a new value as often as needed within the specfile.  The user accesses the value of the Constant after it has been set by using the hash or pound sign (“#”).  For instance, if a user sets a constant as follows:

`<Constant Name=”MyConst”>3.14159</Constant>`

…then the user may subsequently use the Constant as follows:

`<Set Variable=”MyVar”>#MyConst</Set>`

#### 5.6.2 Variables

A variable is a value that can change while dcapp is executing.  The user accesses the value of the Variable after it has been set by using the at sign (“@”).  So, if a user sets variables as follows:

~~~
<Variable Type=”String” InitialValue=”Michael”>MyName</Constant>
<Variable Type=”Decimal” InitialValue=”6”>MyHeight</Constant>
~~~

…then the user may subsequently use the Variable as follows:

`<String>My name is @MyName and I am @MyHeight feet tall.</String>`

#### 5.6.3 Environment Variables

The user may access the value of any available environment variable from within the specfile by prepending the name of the environment variable with a dollar sign (“$”).  For instance, the following String element shows the value of the USER environment variable:

`<String>my user name is $USER</String>`

Note that dcapp makes the following environment variables available to the user:

* dcappOSTYPE
* dcappOSSPEC
* dcappOBJDIR
* dcappBINDIR

These values are set to the return values of the dcapp.app/Contents/dcapp-config script with the following arguments respectively:  `--ostype`, `--osspec`, `--objdir`, and `--bindir`.  Note that using the above environment variables in the specfile in conjunction with the corresponding return values from the dcapp.app/Contents/dcapp-config script in build files are a great way of ensuring that the specfile and build files are pointing to the same files and directories.

Other environment variables provided by dcapp include:

* dcappDisplayHome
* dcappVersion

The _dcappDisplayHome _variable is set to the directory containing the specfile.  It is useful for specifying a path to a Font, Image, etc., with respect to the specfile instead of to the current file, which may change if Include elements are used.  The dcappVersion provides a way to test the current version of dcapp from within the specfile in the event that a display needs to run with two or more versions of dcapp that may or may not be fully compatible from a programming interface perspective.

Besides the above variables, dcapp makes the following environment variables available to the user from within the specfile by setting them if they haven’t already been set:

* USER
* LOGNAME
* HOME
* OSTYPE
* MACHTYPE
* HOST
