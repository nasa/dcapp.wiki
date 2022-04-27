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
|||
| --- | --- |
| **Parent** | (any) |
| **Children** | (any) |
| **Attributes** | (none) |
| **Description** | This element does nothing besides allowing the user to group sub-elements.  This is potentially useful when using XML’s <xi:include> element, which requires included files to be “well-formed”, which means, among other things, that the file must contain only one element at its root level. |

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

