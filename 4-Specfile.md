### 4.1 Root Element

#### 4.1.1 DCAPP

|||
| --- | --- |
| **Parent** | (none) |
| **Children** | (any) |
| **Attributes** | (none) |
| **Description** | All dcapp specfiles must contain this root element.  All of the other elements, described in the following sections, must be enclosed within this root element. |

### 4.2 Universal Elements

These elements may appear anywhere within the dcapp specfile, and they may be embedded within any element that allows children.

#### 4.2.1 Dummy

This element does nothing besides allowing the user to group sub-elements.  This is potentially useful when using XML’s <xi:include> element, which requires included files to be “well-formed”, which means, among other things, that the file must contain only one element at its root level.

|||
| --- | --- |
| **Parent** | (any) |
| **Children** | (any) |
| **Attributes** | (none) |

#### 4.2.2 Include
|||
| --- | --- |
| **Parent** | (any) |
| **Children** | (any) |
| **Attributes** | (none) |
| **Description** | This element inserts the contents of a separate file into this portion of the specfile.  The content of this element must point to a valid XML file containing valid dcapp data via an absolute path or a path relative to the current file. |

#### 4.2.3 If
|||
| --- | --- |
| **Parent** | (any) |
| **Children** | True, False, (any) |
| **Attributes** | Operator, Value, Value1, Value2 |
| **Description** | This element applies the Operator (one of “eq”, “ne”, “gt”, “lt”, “ge”, or “le”) to Value1 and Value2 to evaluate a true or false condition.  If no Operator is defined, then it simply tests Value to determine true or false.  If the logic evaluates to true, then the sub-elements within the “True” element are processed, otherwise, the sub-elements within the “False” element are processed.  If there is no “True” or “False” sub-element defined, the contents of this element are assumed to be contained within a virtual “True” element. |

#### 4.2.4 True
|||
| --- | --- |
| **Parent** | If |
| **Children** | (any) |
| **Attributes** | (none) |
| **Description** | This element simply encloses sub-elements that are to be processed if the logic of the encompassing “If” element resolves to “true”. |

#### 4.2.5 False
|||
| --- | --- |
| **Parent** | If |
| **Children** | (any) |
| **Attributes** | (none) |
| **Description** | This element simply encloses sub-elements that are to be processed if the logic of the encompassing “If” element resolves to “false”. |

#### 4.2.6 Set
|||
| --- | --- |
| **Parent** | (any) |
| **Children** | (none) |
| **Attributes** | Variable, Operator, MinimumValue, MaximumValue |
| **Description** | This sets the value of Variable to a new value defined by the content of the element.  The Operator is “=” by default, but may also be “+=” or “-=” if this element is to be used to increment or decrement Variable (usable only if Variable is a numeric type).  MinimumValue and MaximumValue may optionally be set to bound the new numeric value. |

#### 4.2.7 Animation
|||
| --- | --- |
| **Parent** | (any) |
| **Children** | Set, If |
| **Attributes** | Duration |
| **Description** | For each embedded “Set” element, this takes a snapshot of the current value and gradually sets it to the specified value over the course of the specified Duration.  This is done linearly over each execution of dcapp until Duration is reached, at which point this element goes dormant until it is invoked again. |

### 4.3 Initialization Elements

These elements typically appear near the top of the dcapp specfile.  They define the behavior of subsequent elements within the specfile.

#### 4.3.1 Settings Elements

##### 4.3.1.1 Constant
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (none) |
| **Attributes** | Name |
| **Description** | This allows a user to create a constant that can be accessed subsequently within the specfile.  This is handy for setting values that are used frequently throughout the display.  For instance, the user may set:<br>`<Constant Name=”FontSize”>24</Constant>`<br>The pre-processor will then replace all instances of “#FontSize” in the rest of the specfile with “24”.|

##### 4.3.1.2 Variable
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (none) |
| **Attributes** | Type, InitialValue |
| **Description** | This allows a user to create a variable that can be accessed subsequently within the specfile.  The Type must be either “Decimal”, “Integer”, or “String” (note that “Float” is a valid but deprecated type that is functionally identical to “Decimal”).  For instance, the user may set:<br>`<Variable Type=”Integer”>MyVar</Variable>`<br>Any subsequent elements may then use the associated value by specifying a value of “@MyVar”.  Note that if InitialValue is not specified, the default value is 0 for decimal and integer parameters and an empty string (“”) for string parameters.|

##### 4.3.1.3 Style
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (any) |
| **Attributes** | Name |
| **Description** | This allows a user to define a style, which defines attributes for any element that is used subsequently within the specfile. For instance, the user may set:<br>`<Style Name=”mystyle”>`<br><code>&nbsp;&nbsp;<String Size=”28” Color=”0 0 1”/></code><br>`</Style>`<br>Then, a subsequent “String” element that uses “mystyle” (<String style=”mystyle”…) will be blue and use a font size of 28 by default.  Note that multiple elements may be defined within a single “Style” element.|

##### 4.3.1.4 Defaults
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (any) |
| **Attributes** | (none) |
| **Description** | This allows a user to define default attributes for any element that is used subsequently within the specfile.  For instance, the user may set:<br>`<Defaults>`<br><code>&nbsp;&nbsp;<Rectangle LineWidth=”2” LineColor=”1 0 0”/></code><br>`</Defaults>`<br>Then, all subsequent “Rectangle” elements will be rendered with a red line that is 2 pixels thick by default.  Note that multiple elements may be defined within a single “Defaults” element. |

#### 4.3.2 Input/Output Elements

##### 4.3.2.1 TrickIO
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | FromTrick, ToTrick |
| **Attributes** | Host, Port, DataRate, DisconnectAction |
| **Description** | This construct specifies communication between dcapp and the Trick variable server.  _Host_ specifies the hostname upon which the Trick simulation is executing.  If not specified, the default value is the hostname of the machine upon which dcapp is executing.  _Port_ specifies the port over which communication with the Trick variable server takes place.  If not specified, the default value is 7000.  _DataRate_ specifies the data rate (in seconds) at which Trick will attempt to communicate with dcapp.  If not specified, the default value is 1 second.  _DisconnectAction_ defines the action that dcapp takes if it loses connection with Trick.  Options are “Terminate” or “Reconnect”, with “Terminate” being the default action if none is specified.  Note that the values for Host and Port may be overridden by the command-line arguments outlined in section 3. |

##### 4.3.2.2 FromTrick
|||
| --- | --- |
| **Parent** | TrickIO |
| **Children** | TrickVariable |
| **Attributes** | (none) |
| **Description** | This contains a list of the “TrickVariable” elements that are used to over-write dcapp data with data from the attached Trick simulation. |

##### 4.3.2.3 ToTrick
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | TrickIO |
| **Attributes** | TrickVariable |
| **Description** | This contains a list of the “TrickVariable” elements that are used to over-write Trick simulation data with data from dcapp. |

##### 4.3.2.4 TrickVariable
|||
| --- | --- |
| **Parent** | FromTrick, ToTrick |
| **Children** | (none) |
| **Attributes** | Name, Units |
| **Description** | This element attaches a dcapp “Variable” to the variable in the attached Trick simulation defined by Name.  The user may optionally define the Units of the data within dcapp, which the Trick variable server will use to convert the data, if necessary.  The Units must be a unit string recognizable by Trick.  For instance: <br>`<TrickVariable Name="trickobj.var">MyVar</TrickVariable>` |

##### 4.3.2.5 EdgeIO
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | FromEdge, ToEdge |
| **Attributes** | Host, Port, DataRate |
| **Description** | This construct specifies communication between dcapp and EDGE via EDGE’s remote commanding server server.  Host specifies the hostname upon which EDGE is executing.  If not specified, the default value is the hostname of the machine upon which dcapp is executing.  Port specifies the port over which communication with EDGE takes place.  If not specified, the default value is 5451.  DataRate specifies the data rate (in seconds) at which EDGE will be polled by dcapp.  If not specified, the default value is 1 second. |

##### 4.3.2.6 FromEdge
|||
| --- | --- |
| **Parent** | EdgeIO |
| **Children** | EdgeVariable |
| **Attributes** | (none) |
| **Description** | This contains a list of the “EdgeVariable” elements that are used to over-write dcapp data with data from the attached EDGE instance.  For instance:<br>`<EdgeVariable RcsCommand="doug.node Light set –lit_int">LightCmd</EdgeVariable>`|

##### 4.3.2.7 ToEdge
|||
| --- | --- |
| **Parent** | EdgeIO |
| **Children** | EdgeVariable |
| **Attributes** | (none) |
| **Description** | This contains a list of the “EdgeVariable” elements that are used to over-write EDGE data with data from dcapp. |

##### 4.3.2.8 EdgeVariable
|||
| --- | --- |
| **Parent** | FromEdge, ToEdge |
| **Children** | (none) |
| **Attributes** | RcsCommand |
| **Description** | This element attaches a dcapp “Variable” to the variable in the attached EDGE instance defined by RcsCommand. |

##### 4.3.2.9 CAN
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (none) |
| **Attributes** | Network, ButtonID, ControlID |
| **Description** | This element assigns bezel keys to data associated with a CAN bus based upon Network, ButtonID, and ControlID of the unit associated with this instance of dcapp.  The bezel keys are processed via the “Button” and/or “BezelEvent” elements. |

##### 4.3.2.10 UEI
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (none) |
| **Attributes** | Port, BezelID |
| **Description** | This element assigns bezel keys to data associated with a UEI controller based upon the Port of the UEI and the BezelID of the unit associated with this instance of dcapp.  The bezel keys are processed via the “Button” and/or “BezelEvent” elements. |

##### 4.3.2.11 Hagstrom
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (none) |
| **Attributes** | SerialNumber |
| **Description** | This element assigns bezel keys to data associated with a Hagstrom device.  The user may specify a SerialNumber of the Hagstrom device it wants to associate with in case multiple devices are connected to the computer.  If SerialNumber isn’t specified, then dcapp will attach to the first Hagstrom device it discovers.  The bezel keys are processed via the “Button” and/or “BezelEvent” elements. |

#### 4.3.3 Logic Element

##### 4.3.3.1 DisplayLogic
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | (none) |
| **Attributes** | (none) |
| **Description** | The content of this element specifies a shared object file to be linked into dcapp at execution time.  See section 5.3 for more information about the format and content of this file. |

### 4.4 Display Setup

##### 4.4.1 Window
|||
| --- | --- |
| **Parent** | DCAPP |
| **Children** | Panel |
| **Attributes** | X, Y, Width, Height, FullScreen, ActiveDisplay, ForceUpdate |
| **Description** | This defines the position (X and Y) and size (Width and Height) of the window containing the dcapp displays.  If FullScreen is set to “true”, “yes”, or “on”, the window will be rendered full screen regardless of X, Y, Width, and Height settings.  The ActiveDisplay attribute allows the user to assign a variable to determine which display is active at any given time.  If the value of this variable corresponds to the DisplayIndex of a given panel (see below), then that panel becomes the active display.  By default, dcapp only updates when it senses an event (a mouse event, input data change, etc.), but the user may set ForceUpdate to specify an interval, in seconds, after which dcapp will automatically update. |

##### 4.4.2 Panel
|||
| --- | --- |
| **Parent** | Window |
| **Children** | (display primitives) |
| **Attributes** | DisplayIndex, BackgroundColor, VirtualWidth, VirtualHeight |
| **Description** | This contains all of the display primitives for a given display panel.  The DisplayIndex attribute is used to define when this display is the active display.  BackgroundColor specifies the background color for the panel.  See section 5.1 for information on specifying color.  If not specified, the default color is black (“0 0 0”).  VirtualWidth and VirtualHeight define the user-specified geometry of the display panel, which is used to render the position and size of the display primitives.  If not specified, the default geometry is 100x100 units. |

### 4.5 Display Primitives

The display primitives are the building blocks that define how the individual display panels look, feel, and react to user input.  They are grouped into two primary classifications:  visual primitives, which are primitives that render data to the screen, and event primitives, which are primitives that handle user input.

#### 4.5.1 Visual Primitives

##### 4.5.1.1 Container
|||
| --- | --- |
| **Parent** |  |
| **Children** |  |
| **Attributes** |  |
| **Description** |  |

##### 4.5.1.
|||
| --- | --- |
| **Parent** |  |
| **Children** |  |
| **Attributes** |  |
| **Description** |  |

##### 4.5.1.
|||
| --- | --- |
| **Parent** |  |
| **Children** |  |
| **Attributes** |  |
| **Description** |  |

##### 4.5.1.
|||
| --- | --- |
| **Parent** |  |
| **Children** |  |
| **Attributes** |  |
| **Description** |  |

##### 4.5.1.
|||
| --- | --- |
| **Parent** |  |
| **Children** |  |
| **Attributes** |  |
| **Description** |  |

##### 4.5.1.
|||
| --- | --- |
| **Parent** |  |
| **Children** |  |
| **Attributes** |  |
| **Description** |  |

##### 4.5.1.
|||
| --- | --- |
| **Parent** |  |
| **Children** |  |
| **Attributes** |  |
| **Description** |  |

##### 4.5.1.
|||
| --- | --- |
| **Parent** |  |
| **Children** |  |
| **Attributes** |  |
| **Description** |  |

##### 4.5.1.
|||
| --- | --- |
| **Parent** |  |
| **Children** |  |
| **Attributes** |  |
| **Description** |  |

##### 4.5.1.
|||
| --- | --- |
| **Parent** |  |
| **Children** |  |
| **Attributes** |  |
| **Description** |  |

##### 4.5.1.
|||
| --- | --- |
| **Parent** |  |
| **Children** |  |
| **Attributes** |  |
| **Description** |  |

##### 4.5.1.
|||
| --- | --- |
| **Parent** |  |
| **Children** |  |
| **Attributes** |  |
| **Description** |  |
