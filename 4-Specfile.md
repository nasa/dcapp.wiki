### Root Element

#### DCAPP

|||
| --- | --- |
| **Parent** | (none) |
| **Children** | (any) |
| **Attributes** | (none) |
| **Description** | All dcapp specfiles must contain this root element.  All of the other elements, described in the following sections, must be enclosed within this root element. |

### Universal Elements

These elements may appear anywhere within the dcapp specfile, and they may be embedded within any element that allows children.

#### Dummy

This element does nothing besides allowing the user to group sub-elements.  This is potentially useful when using XML’s <xi:include> element, which requires included files to be “well-formed”, which means, among other things, that the file must contain only one element at its root level.

|||
| --- | --- |
| **Parent** | (any) |
| **Children** | (any) |
| **Attributes** | (none) |

#### Include
|||
| --- | --- |
| **Parent** | (any) |
| **Children** | (any) |
| **Attributes** | (none) |
| **Description** | This element inserts the contents of a separate file into this portion of the specfile.  The content of this element must point to a valid XML file containing valid dcapp data via an absolute path or a path relative to the current file. |

#### If
|||
| --- | --- |
| **Parent** | (any) |
| **Children** | True, False, (any) |
| **Attributes** | Operator, Value, Value1, Value2 |
| **Description** | This element applies the Operator (one of “eq”, “ne”, “gt”, “lt”, “ge”, or “le”) to Value1 and Value2 to evaluate a true or false condition.  If no Operator is defined, then it simply tests Value to determine true or false.  If the logic evaluates to true, then the sub-elements within the “True” element are processed, otherwise, the sub-elements within the “False” element are processed.  If there is no “True” or “False” sub-element defined, the contents of this element are assumed to be contained within a virtual “True” element. |

#### True
|||
| --- | --- |
| **Parent** | If |
| **Children** | (any) |
| **Attributes** | (none) |
| **Description** | This element simply encloses sub-elements that are to be processed if the logic of the encompassing “If” element resolves to “true”. |

#### False
|||
| --- | --- |
| **Parent** | If |
| **Children** | (any) |
| **Attributes** | (none) |
| **Description** | This element simply encloses sub-elements that are to be processed if the logic of the encompassing “If” element resolves to “false”. |

#### Blink
|||
| --- | --- |
| **Parent** | (any) |
| **Children** | (any) |
| **Attributes** | Frequency, DutyCycle, Duration, FnStartBlink |
| **Description** | This element blinks child elements at a given rate. Frequency is the frequency (Hz) at which elements blink. DutyCycle is the on/off period the elements are on per frequency cycle (0..1). Duration is the length in seconds that the blinking occurs before ending. FnStartBlink is the variable used to start the blinking, OR to stop the blinking if the duration is set to -1 (infinite).

#### Mask
|||
| --- | --- |
| **Parent** | (any) |
| **Children** | Stencil, Projection |
| **Attributes** | (none) |
| **Description** | This element allows the user to draw child elements inside a custom stencil, so that primitives inside do not render outside of the stencil, regardless of those primitives' positions. The custom shape to draw into are all elements within the "Stencil" child. The elements to draw within that stencil go into "Projection".

#### Stencil
|||
| --- | --- |
| **Parent** | Mask |
| **Children** | (any) |
| **Attributes** | (none) |
| **Description** | This element simply encloses sub-elements that are to draw the stencil pattern used in the parent "Mask" primitive. |

#### Projection
|||
| --- | --- |
| **Parent** | Mask |
| **Children** | (any) |
| **Attributes** | (none) |
| **Description** | This element simply encloses sub-elements that are to draw the projected graphics used in the parent "Mask" primitive. |

#### Set
|||
| --- | --- |
| **Parent** | (any) |
| **Children** | (none) |
| **Attributes** | Variable, Operator, MinimumValue, MaximumValue |
| **Description** | This sets the value of Variable to a new value defined by the content of the element.  The Operator is “=” by default, but may also be “+=” or “-=” if this element is to be used to increment or decrement Variable (usable only if Variable is a numeric type).  MinimumValue and MaximumValue may optionally be set to bound the new numeric value. |

#### Animation
|||
| --- | --- |
| **Parent** | (any) |
| **Children** | Set, If |
| **Attributes** | Duration |
| **Description** | For each embedded “Set” element, this takes a snapshot of the current value and gradually sets it to the specified value over the course of the specified Duration.  This is done linearly over each execution of dcapp until Duration is reached, at which point this element goes dormant until it is invoked again. |

### Initialization Elements

These elements typically appear near the top of the dcapp specfile.  They define the behavior of subsequent elements within the specfile.

#### Settings Elements

##### Constant
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (none) |
| **Attributes** | Name |
| **Description** | This allows a user to create a constant that can be accessed subsequently within the specfile.  This is handy for setting values that are used frequently throughout the display.  For instance, the user may set:<br>`<Constant Name=”FontSize”>24</Constant>`<br>The pre-processor will then replace all instances of “#FontSize” in the rest of the specfile with “24”.|

##### Variable
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (none) |
| **Attributes** | Type, InitialValue |
| **Description** | This allows a user to create a variable that can be accessed subsequently within the specfile.  The Type must be either “Decimal”, “Integer”, or “String” (note that “Float” is a valid but deprecated type that is functionally identical to “Decimal”).  For instance, the user may set:<br>`<Variable Type=”Integer”>MyVar</Variable>`<br>Any subsequent elements may then use the associated value by specifying a value of “@MyVar”.  Note that if InitialValue is not specified, the default value is 0 for decimal and integer parameters and an empty string (“”) for string parameters.|

##### Style
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (any) |
| **Attributes** | Name |
| **Description** | This allows a user to define a style, which defines attributes for any element that is used subsequently within the specfile. For instance, the user may set:<br>`<Style Name=”mystyle”>`<br><code>&nbsp;&nbsp;<String Size=”28” Color=”0 0 1”/></code><br>`</Style>`<br>Then, a subsequent “String” element that uses “mystyle” (<String style=”mystyle”…) will be blue and use a font size of 28 by default.  Note that multiple elements may be defined within a single “Style” element.|

##### Defaults
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (any) |
| **Attributes** | (none) |
| **Description** | This allows a user to define default attributes for any element that is used subsequently within the specfile.  For instance, the user may set:<br>`<Defaults>`<br><code>&nbsp;&nbsp;<Rectangle LineWidth=”2” LineColor=”1 0 0”/></code><br>`</Defaults>`<br>Then, all subsequent “Rectangle” elements will be rendered with a red line that is 2 pixels thick by default.  Note that multiple elements may be defined within a single “Defaults” element. |

#### Input/Output Elements

##### TrickIO
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | FromTrick, ToTrick |
| **Attributes** | Host, Port, DataRate, DisconnectAction |
| **Description** | This construct specifies communication between dcapp and the Trick variable server.  _Host_ specifies the hostname upon which the Trick simulation is executing.  If not specified, the default value is the hostname of the machine upon which dcapp is executing.  _Port_ specifies the port over which communication with the Trick variable server takes place.  If not specified, the default value is 7000.  _DataRate_ specifies the data rate (in seconds) at which Trick will attempt to communicate with dcapp.  If not specified, the default value is 1 second.  _DisconnectAction_ defines the action that dcapp takes if it loses connection with Trick.  Options are “Terminate” or “Reconnect”, with “Terminate” being the default action if none is specified.  Note that the values for Host and Port may be overridden by the command-line arguments outlined in section 3. |

##### FromTrick
|||
| --- | --- |
| **Parent** | TrickIO |
| **Children** | TrickVariable, TrickMethod |
| **Attributes** | (none) |
| **Description** | This contains a list of the “TrickVariable” elements that are used to over-write dcapp data with data from the attached Trick simulation. |

##### ToTrick
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | TrickIO |
| **Attributes** | TrickVariable |
| **Description** | This contains a list of the “TrickVariable” elements that are used to over-write Trick simulation data with data from dcapp. |

##### TrickVariable
|||
| --- | --- |
| **Parent** | FromTrick, ToTrick |
| **Children** | (none) |
| **Attributes** | Name, Units |
| **Description** | This element attaches a dcapp “Variable” to the variable in the attached Trick simulation defined by Name.  The user may optionally define the Units of the data within dcapp, which the Trick variable server will use to convert the data, if necessary.  The Units must be a unit string recognizable by Trick.  For instance: <br>`<TrickVariable Name="trickobj.var">MyVar</TrickVariable>` |

##### TrickMethod
|||
| --- | --- |
| **Parent** | ToTrick |
| **Children** | TrickMethodParameter |
| **Attributes** | Variable, Name |
| **Description** | This element attaches a dcapp “Variable” to a model method in the attached Trick simulation defined by the Name. The function can call optional parameters using any number of child "TrickMethodParameter" elements.

##### EdgeIO
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | FromEdge, ToEdge |
| **Attributes** | Host, Port, DataRate |
| **Description** | This construct specifies communication between dcapp and EDGE via EDGE’s remote commanding server server.  Host specifies the hostname upon which EDGE is executing.  If not specified, the default value is the hostname of the machine upon which dcapp is executing.  Port specifies the port over which communication with EDGE takes place.  If not specified, the default value is 5451.  DataRate specifies the data rate (in seconds) at which EDGE will be polled by dcapp.  If not specified, the default value is 1 second. |

##### FromEdge
|||
| --- | --- |
| **Parent** | EdgeIO |
| **Children** | EdgeVariable |
| **Attributes** | (none) |
| **Description** | This contains a list of the “EdgeVariable” elements that are used to over-write dcapp data with data from the attached EDGE instance.  For instance:<br>`<EdgeVariable RcsCommand="doug.node Light set –lit_int">LightCmd</EdgeVariable>`|

##### ToEdge
|||
| --- | --- |
| **Parent** | EdgeIO |
| **Children** | EdgeVariable |
| **Attributes** | (none) |
| **Description** | This contains a list of the “EdgeVariable” elements that are used to over-write EDGE data with data from dcapp. |

##### EdgeVariable
|||
| --- | --- |
| **Parent** | FromEdge, ToEdge |
| **Children** | (none) |
| **Attributes** | RcsCommand |
| **Description** | This element attaches a dcapp “Variable” to the variable in the attached EDGE instance defined by RcsCommand. |

##### CAN
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (none) |
| **Attributes** | Network, ButtonID, ControlID |
| **Description** | This element assigns bezel keys to data associated with a CAN bus based upon Network, ButtonID, and ControlID of the unit associated with this instance of dcapp.  The bezel keys are processed via the “Button” and/or “BezelEvent” elements. |

##### UEI
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (none) |
| **Attributes** | Port, BezelID |
| **Description** | This element assigns bezel keys to data associated with a UEI controller based upon the Port of the UEI and the BezelID of the unit associated with this instance of dcapp.  The bezel keys are processed via the “Button” and/or “BezelEvent” elements. |

##### Hagstrom
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (none) |
| **Attributes** | SerialNumber |
| **Description** | This element assigns bezel keys to data associated with a Hagstrom device.  The user may specify a SerialNumber of the Hagstrom device it wants to associate with in case multiple devices are connected to the computer.  If SerialNumber isn’t specified, then dcapp will attach to the first Hagstrom device it discovers.  The bezel keys are processed via the “Button” and/or “BezelEvent” elements. |

#### Logic Element

##### DisplayLogic
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (none) |
| **Attributes** | (none) |
| **Description** | The content of this element specifies a shared object file to be linked into dcapp at execution time.  See section 5.3 for more information about the format and content of this file. |

### Display Setup

##### Window
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | Panel |
| **Attributes** | X, Y, Width, Height, FullScreen, ActiveDisplay, ForceUpdate |
| **Description** | This defines the position (X and Y) and size (Width and Height) of the window containing the dcapp displays.  If FullScreen is set to “true”, “yes”, or “on”, the window will be rendered full screen regardless of X, Y, Width, and Height settings.  The ActiveDisplay attribute allows the user to assign a variable to determine which display is active at any given time.  If the value of this variable corresponds to the DisplayIndex of a given panel (see below), then that panel becomes the active display.  By default, dcapp only updates when it senses an event (a mouse event, input data change, etc.), but the user may set ForceUpdate to specify an interval, in seconds, after which dcapp will automatically update. |

##### Panel
|||
| --- | --- |
| **Parent** | Window |
| **Children** | (display primitives) |
| **Attributes** | DisplayIndex, BackgroundColor, VirtualWidth, VirtualHeight |
| **Description** | This contains all of the display primitives for a given display panel.  The DisplayIndex attribute is used to define when this display is the active display.  BackgroundColor specifies the background color for the panel.  See section 5.1 for information on specifying color.  If not specified, the default color is black (“0 0 0”).  VirtualWidth and VirtualHeight define the user-specified geometry of the display panel, which is used to render the position and size of the display primitives.  If not specified, the default geometry is 100x100 units. |

### Display Primitives

The display primitives are the building blocks that define how the individual display panels look, feel, and react to user input.  They are grouped into two primary classifications:  visual primitives, which are primitives that render data to the screen, and event primitives, which are primitives that handle user input.

#### Visual Primitives

##### Container
|||
| --- | --- |
| **Parent** | Panel, Container, Button, Active, Inactive, On, Transition, Off |
| **Children** | (display primitives) |
| **Attributes** | X, Y, OriginX, OriginY, Width, Height, HorizontalAlign, VerticalAlign, VirtualWidth, VirtualHeight, Rotate |
| **Description** | This redefines the coordinate frame for subsequent primitives by allowing the user to define a box of size Width by Height at position X, Y (with respect to OriginX and OriginY), and aligned by HorizontalAlign and VerticalAlign, within the current coordinate frame.  The new coordinate frame can also be rotated by Rotate degrees from the current coordinate frame, and the new coordinate frame uses VirtualWidth and VirtualHeight to define the width and height of subsequent elements within the new frame. |

##### Line
|||
| --- | --- |
| **Parent** | Panel, Container, Button, Active, Inactive, On, Transition, Off |
| **Children** | Vertex |
| **Attributes** | LineWidth, Color, Pattern, Factor |
| **Description** | This attaches the enclosed “Vertex” primitives to form a single, continuous line with the specified LineWidth and Color. Pattern is an optional 16-bit hexadecimal number used to determine the pixel pattern of the line (e.g. solid [default] = 0xFFFF, dashed = 0xFF00). Factor is an optional multiplier for each bit in the line. For example, scale factor 3 will repeat each bit 3 times before the next bit in the pattern is used (default is 1). |

##### Polygon
|||
| --- | --- |
| **Parent** | Panel, Container, Button, Active, Inactive, On, Transition, Off |
| **Children** | Vertex, OnPress, OnRelease |
| **Attributes** | FillColor, LineColor, LineWidth, LinePattern, LineFactor |
| **Description** | This attaches the enclosed “Vertex” primitives to form a polygon.  The polygon is filled with FillColor and outlined with a line of color LineColor and a width of LineWidth.  If FillColor is not set, then the polygon is not filled.  Likewise, if LineColor and LineWidth are not set, then the polygon is not outlined.  LinePattern is an optional 16-bit hexadecimal number used to determine the pixel pattern of the outline. LineFactor is an optional multiplier for each bit in the outline. Note that this primitive works well for convex polygons, but the behavior for polygons with concave vertices is undefined. |

##### Vertex
|||
| --- | --- |
| **Parent** | Panel, Container, Button, Active, Inactive, On, Transition, Off |
| **Children** | (none) |
| **Attributes** | X, Y, OriginX, OriginY |
| **Description** | This defines the X and Y coordinates (with respect to OriginX and OriginY) of a vertex within a “Line” or “Polygon” primitive. |

##### Rectangle
|||
| --- | --- |
| **Parent** | Panel, Container, Button, Active, Inactive, On, Transition, Off |
| **Children** | OnPress, OnRelease |
| **Attributes** | X, Y, OriginX, OriginY, Width, Height, HorizontalAlign, VerticalAlign, Rotate, FillColor, LineColor, LineWidth, LinePattern, LineFactor |
| **Description** | This renders a rectangle based upon the location, origin, size, alignment, and orientation specified by the user.  The rectangle is filled with FillColor and outlined with a line of color LineColor and a width of LineWidth.  If FillColor is not set, then the rectangle is not filled.  Likewise, if LineColor and LineWidth are not set, then the rectangle is not outlined. LinePattern is an optional 16-bit hexadecimal number used to determine the pixel pattern of the outline. LineFactor is an optional multiplier for each bit in the outline. |

##### Circle
|||
| --- | --- |
| **Parent** | Panel, Container, Button, Active, Inactive, On, Transition, Off |
| **Children** | OnPress, OnRelease |
| **Attributes** | X, Y, OriginX, OriginY, HorizontalAlign, VerticalAlign, Radius, Segments, FillColor, LineColor, LineWidth, LinePattern, LineFactor |
| **Description** | This renders a circle based upon the location, origin, radius, and alignment specified by the user.  The user may also specify the number of straight-line segments used to render the circle via Segments (default is 80).  The circle is filled with FillColor and outlined with a line of color LineColor and a width of LineWidth.  If FillColor is not set, then the circle is not filled.  Likewise, if LineColor and LineWidth are not set, then the circle is not outlined. LinePattern is an optional 16-bit hexadecimal number used to determine the pixel pattern of the outline. LineFactor is an optional multiplier for each bit in the outline. |

##### String
|||
| --- | --- |
| **Parent** | Panel, Container, Button, Active, Inactive, On, Transition, Off |
| **Children** | (none) |
| **Attributes** | X, Y, OriginX, OriginY, Rotate, Size, HorizontalAlign, VerticalAlign, Color, BackgroundColor, ShadowOffset, Font, Face, ForceMono, LineColor |
| **Description** | This renders a character string based on the location, origin, size, alignment, and rotation specified by the user.  The user may also specify the Font and Face.  Note that Font must point to a valid FreeType-accessible font file (most modern font files are FreeType-accessible) via an absolute path or a path relative to the current file.  Different font files offer different options for Face, but typical options include “Bold”, “Italic”, etc., and if Face is not specified, the default face for the font is used.  The ForceMono optional flag accommodates three possible values: “Numeric”, “Alphanumeric”, or “All”.  This allows the user to render some or all of the characters in a variable-width font as fixed width.  The user may specify font Color with an optional BackgroundColor, and ShadowOffset allows the user to specify the offset of a shadow to be rendered behind the font (no shadow is rendered if ShadowOffset is not set).  The content of this element is the string to be rendered, and it may contain static text, variable text, or both.  dcapp variables may be accessed using the ampersand: “@MyVar”, as well as an optional C-format specifier contained within parentheses:  “@MyVar(%.2f)”.  The user may also specify an UpdateRate, in seconds, which reduces the rate at which data is rendered to the screen, thereby eliminating unnecessarily fast updates that are difficult to read.  The user may also specify a ZeroTrim value.  If the absolute value of the data to be displayed is below this threshold, it will display as “0”.  This can eliminate things like “-0” or unrealistically small numbers on the display. |

##### Image
|||
| --- | --- |
| **Parent** | Panel, Container, Button, Active, Inactive, On, Transition, Off |
| **Children** | OnPress, OnRelease |
| **Attributes** | X, Y, OriginX, OriginY, Width, Height, HorizontalAlign, VerticalAlign, Rotate, File |
| **Description** | This renders an image based on the location, origin, size, alignment, and rotation specified by the user.  The File element must point to a graphical file in a format usable by dcapp (see section 5.3) via an absolute path or a path relative to the current file.  If the File element isn’t specified, the path to the graphical file may be specified within the content of this element, but this is a deprecated capability. |

##### PixelStream
|||
| --- | --- |
| **Parent** | Panel, Container, Button, Active, Inactive, On, Transition, Off |
| **Children** | (none) |
| **Attributes** | X, Y, OriginX, OriginY, Width, Height, HorizontalAlign, VerticalAlign, Rotate, Protocol, Host, Port, Path, SharedMemoryKey, File, TestPattern |
| **Description** | This renders a dynamic image based on the location, origin, size, alignment, and rotation specified by the user.  The dynamic image must be generated by a separate package running a compatible PixelStream writer.  Protocol is either “File”, “MJPEG”, “TCP”, or “VSM” (“File” is typically best if the writer is on the same computer as dcapp, and “MJPEG” is typically best if the writer is on a remote computer.  “VSM” is designed specifically for use with the video stream manager (VSM) application).  Note that “MJPEG” and “VSM” only work IF the user has installed libjpeg (or libjpeg-turbo) and curl on their computer.  For “File”, the user must specify a SharedMemoryKey, which provides shared memory space for hand-shaking, and a File, which provides disk space containing image RGB information, that matches those settings for the writer.  For “MJPEG” or “TCP”, the user must provide the name of the remote Host (default is “localhost”) and the Port number (default for “MJPEG” is “80”) used by the PixelStream writer.  Also for “MJPEG” the user may specify a Path in addition to Host and Port.  “VSM” requires the user to specify a Host and Port for the VSM application as well as Camera, which specifies the name of the camera to be requested from VSM (this is typically a variable name).  A user may also specify a Path for VSM that overrides the default path passed back by VSM.  If the user specifies a TestPattern file in a graphical format usable by dcapp (see section 5.3) via an absolute path or a path relative to the current file, then the image associated with this file will be displayed if the PixelStream is not currently connected to a PixelStream source. |

##### UPSMap
|||
| --- | --- |
| **Parent** | Panel, Container, Button, Active, Inactive, On, Transition, Off |
| **Children** | Textures, Points, MapTexture, MapImage, MapString |
| **Attributes** | X, Y, Latitude, Longitude, PolarAxisOffset, LatOrigin, LatOuter, Zoom, Width, Height, HorizontalAlign, VerticalAlign, EnableIcon, EnableTrail, TrailColor, TrailWidth, FnClearTrail, TrailResolution, EnableInverseTheta, IconFile, IconWidth, IconHeight, IconRotationOffset, ZoneLon1, ZoneLat1, … ZonLon4, ZoneLat4, Yaw, YawOffset, EnableCircularMap, EnableTrackUp |
| **Description** | This renders a UPS map based on the location, origin, size, alignment, and rotation specified by the user.  The File element must point to a graphical file in a format usable by dcapp (see section 5.3) via an absolute path or a path relative to the current file.  If the File element isn’t specified, the path to the graphical file may be specified within the content of this element, but this is a deprecated capability. Latitude and Longitude are the current position on the map being rendered. PolarAxisOffset specifies the longitude at which the polar axis is set. LatOrigin and LatOuter specify the latitude range of the map. EnableIcon and EnableTrail enable a positional icon and trail showing the current position and traverse path. FnClearTrail clears the trail through incrementing the an integer. TrailResolution is a value which increases the resolution with a smaller value (0..1). EnableInverseTheta inverts the direction in which the longitude increases. IconFile allows the user to specify a custom positional icon image. IconRotationOffset allows the user to rotate the image to align with the traverse path. ZoneLonN and ZoneLatN creates a custom quadrilateral zone rendered on the map. Yaw and Yawoffset are used as a variable input to set the yaw orientation of the user, instead of backtracking latlong. EnableTrackUp positions the user so they are always facing up, and the map rotates underneath.<br>Textures is a child consisting of MapTexture elements, which allows the user to set multiple map textures to change between. Points consist of MapImage and MapString elements, both of which allow the user to specify images and strings at a latlong to render graphics within the map. See samples/maps/maps.xml for an example. |

##### UTMMap
|||
| --- | --- |
| **Parent** | Panel, Container, Button, Active, Inactive, On, Transition, Off |
| **Children** | Textures, Points, MapTexture, MapImage, MapString |
| **Attributes** | X, Y, Latitude, Longitude, LonMin, LonMax, LatMin, LatMax, Zoom, Width, Height, HorizontalAlign, VerticalAlign, EnableIcon, EnableTrail, TrailColor, TrailWidth, FnClearTrail, TrailResolution, IconFile, IconWidth, IconHeight, IconRotationOffset, ZoneLon1, ZoneLat1, … ZonLon4, ZoneLat4 |
| **Description** | This renders a UTM map based on the location, origin, size, alignment, and rotation specified by the user.  The File element must point to a graphical file in a format usable by dcapp (see section 5.3) via an absolute path or a path relative to the current file.  If the File element isn’t specified, the path to the graphical file may be specified within the content of this element, but this is a deprecated capability. Latitude and Longitude are the current position on the map being rendered LatMin, LatMax, LonMin, LonMax, specify the bounds of the latlong of the map. EnableIcon and EnableTrail enable a positional icon and trail showing the current position and traverse path. FnClearTrail clears the trail through incrementing the an integer. TrailResolution is a value which increases the resolution with a smaller value (0..1). IconFile allows the user to specify a custom positional icon image. IconRotationOffset allows the user to rotate the image to align with the traverse path. ZoneLonN and ZoneLatN creates a custom quadrilateral zone rendered on the map. Yaw and Yawoffset are used as a variable input to set the yaw orientation of the user, instead of backtracking latlong. EnableTrackUp positions the user so they are always facing up, and the map rotates underneath.<br>Textures is a child consisting of MapTexture elements, which allows the user to set multiple map textures to change between. Points consist of MapImage and MapString elements, both of which allow the user to specify images and strings at a latlong to render graphics within the map. See samples/maps/maps.xml for an example |

##### ADI
|||
| --- | --- |
| **Parent** | Panel, Container, Button, Active, Inactive, On, Transition, Off |
| **Children** | (none) |
| **Attributes** | X, Y, OriginX, OriginY, Width, Height, HorizontalAlign, VerticalAlign, OuterRadius, BallRadius, ChevronWidth, ChevronHeight, BallFile, CoverFile, Roll, Pitch, Yaw, RollError, PitchError, YawError, RollRate, PitchRate, YawRate, RateMax, NeedleColor, HideNeedles, HideRateIndicators, RateIndicatorColor |
| **Description** | This renders an attitude direction indicator (ADI), or 8-ball, used in flying vehicles to show attitude (pitch/yaw/roll) information.  It is rendered with the location, origin, size, and alignment information provided by the user.  The user may also customize OuterRadius, BallRadius, ChevronWidth, and ChevronHeight.  BallFile and CoverFile allow the user to specify an image to overlay on the 8-ball and an image for the instrument face.  Roll, Pitch, Yaw, RollError, PitchError, and YawError point to variables used to drive the information on the ADI. Optionally, RollRate, PitchRate, and YawRate can be used to drive rate indicators on the outside of the ball. NeedleColor and RateIndicatorColor may be used to customize the color of the markers. |

#### Event Primitives

##### Button
|||
| --- | --- |
| **Parent** | Panel, Container |
| **Children** | Active, Inactive, On, Transition, Off, OnPress, OnRelease, (display primitives) |
| **Attributes** | X, Y, OriginX, OriginY, Width, Height, HorizontalAlign, VerticalAlign, Rotate, Type, Key, KeyASCII, BezelKey, Variable, On, Off, SwitchVariable, SwitchOn, SwitchOff, IndicatorVariable, IndicatorOn, ActiveVariable, ActiveOn |
| **Description** |  |

##### Active
|||
| --- | --- |
| **Parent** | Button |
| **Children** | (display primitives) |
| **Attributes** | (none) |
| **Description** | This contains a list of primitives to be rendered when a Button is in the “active” state (when ActiveVariable is set to the ActiveOn value). |

##### Inactive
|||
| --- | --- |
| **Parent** | Button |
| **Children** | (display primitives) |
| **Attributes** | (none) |
| **Description** | This contains a list of primitives to be rendered when a Button is in the “inactive” state (when ActiveVariable is not set to the ActiveOn value). |

##### On
|||
| --- | --- |
| **Parent** | Button |
| **Children** | (display primitives) |
| **Attributes** | (none) |
| **Description** | This contains a list of primitives to be rendered when a Button is in the “on” state (when IndicatorVariable is set to the IndicatorOn value). |

##### Transition
|||
| --- | --- |
| **Parent** | Button |
| **Children** | (display primitives) |
| **Attributes** | (none) |
| **Description** | This contains a list of primitives to be rendered when a Button is in the “transition” state (when IndicatorVariable and SwitchVariable are in different states). |

##### Off
|||
| --- | --- |
| **Parent** | Button |
| **Children** | (display primitives) |
| **Attributes** | (none) |
| **Description** | This contains a list of primitives to be rendered when a Button is in the “off” state (when IndicatorVariable is not set to the IndicatorOn value). |

##### MouseMotion
|||
| --- | --- |
| **Parent** | Panel, Container |
| **Children** | (none) |
| **Attributes** | XVariable, YVariable |
| **Description** | This element provides the user with the current X and Y position of the mouse within the context of the Panel or Container within which it exists.  Note that if this element is active, it will sense any mouse motion as an event, which will trigger a display update, which can be computationally expensive. |

##### MouseEvent
|||
| --- | --- |
| **Parent** | Panel, Container |
| **Children** | OnPress, OnRelease, Set, If, Animation |
| **Attributes** | X, Y, OriginX, OriginY, Width, Height, HorizontalAlign, VerticalAlign |
| **Description** | This element sets up a listener to react when the mouse is pressed or released in a bounding volume specified by this element’s attributes.  The listener then executes the elements contained within its “OnPress” and “OnRelease” elements.  If there is no “OnPress” or “OnRelease” sub-element defined, the contents of this element are assumed to be contained within a virtual “OnPress” element. |

##### KeyboardEvent
|||
| --- | --- |
| **Parent** | Panel, Container |
| **Children** | OnPress, OnRelease, Set, If, Animation |
| **Attributes** | Key, KeyASCII |
| **Description** | This element sets up a listener to react when a specified key on a keyboard is pressed or released.  The key can be specified either with Key (for instance “a”, “b”, “Q”, “3”, “$”, etc.) or with KeyASCII if the user wishes to specify a key that is not easily specifiable in an XML file (for instance, “8” to represent the “backspace” key).  The listener then executes the elements contained within its “OnPress” and “OnRelease” elements.  If there is no “OnPress” or “OnRelease” sub-element defined, the contents of this element are assumed to be contained within a virtual “OnPress” element. |

##### BezelEvent
|||
| --- | --- |
| **Parent** | Panel, Container |
| **Children** | OnPress, OnRelease, Set, If, Animation |
| **Attributes** | Key |
| **Description** | This element sets up a listener to react when a specified bezel Key is pressed or released.  The listener then executes the elements contained within its “OnPress” and “OnRelease” elements.  If there is no “OnPress” or “OnRelease” sub-element defined, the contents of this element are assumed to be contained within a virtual “OnPress” element. |

##### OnPress
|||
| --- | --- |
| **Parent** | Button, MouseEvent, KeyboardEvent, BezelEvent |
| **Children** | Set, If, Animation |
| **Attributes** | (none) |
| **Description** | This element defines a list of actions to take if the parent element senses a “press” condition. |

##### OnRelease
|||
| --- | --- |
| **Parent** | Button, MouseEvent, KeyboardEvent, BezelEvent |
| **Children** | Set, If, Animation |
| **Attributes** | (none) |
| **Description** | This element defines a list of actions to take if the parent element senses a “release” condition. |