Attributes marked with * are optional

# General
Every Tweak is stored as a JSON Object. Each Tweak can store the following data:
* **Name [String]**: Name of the Tweak
* **Author [String]**: Name of the Tweak Author
* *Description [String]: Description of the Tweak
* *Tags [List<String>]: List arbitrary Tags for the Tweak
* *Parameters [List<Parameter>]: List of parameters that can be used in patches
* *Patches [List<Patch>]: List of patches that modify the ROM

# Parameter
A Tweak Parameter is a JSON Object that defines a configurable parameter for the user. This parameter may be used in expressions in Patches.
Each Tweak Parameter can store the following data:
* **Name [String]**: Name of the parameter, which can later be referenced in a patch
* *DisplayName [String]: Name that gets displayed in MAGE's Tweak Manager
* *Description [String]: Description of the parameter
* *Value [Number]: Default Value for the parameter
* *Type [Value|Selection|Toggle]: Type of parameter input used in MAGE's Tweak Manager
* *Options [List<Expression>]: List of additional information depending on the parameter Type

## Parameter Types
There are three types that a parameter can use

### Value
The Value Parameter Type allows the user to input a numeric value. Minimum and maximum values can be defined by adding up to two entries to the Parameter's Options List.  
Example: ``"Options": ["0x0", "0xFF"]`` requires the user's input to be between 0 and 255 (0xFF).

### Selection
The Selection Parameter Type allows the user to choose between a set of predefined values. A selection requires the usage of the Options attribute of the Parameter. The Options list is used to group Keys with Values in the following pattern: ``[Key1, Value1, Key2, Value2...]``  
Example: ``"Options": ["Normal Height", "0x17", "Short height", "0x10"]`` allows the user to choose between two options (Normal Height and Short Height) in MAGE's Tweak Manager.  
Due to this grouping, the Options List is required to have an even amount of entries.  
If a default Value is set, it has to be part of the Values passed in the Options attribute of the Parameter.

### Toggle
The Toggle Parameter allows the user to toggle a parameter on or off. It does not use any values from the Options attribute of the Parameter.  
A Toggle Parameter gets represented as a checkbox in MAGE's Tweak Manager. The parameter will have the value 0 (unchecked) or 1 (checked) depending on the checkbox' state.  
If a default Value is set, everything larger than 0 will be considered as checked.

# Patch
A Tweak Patch defines a single change or a list of changes at a specific location in the ROM. Each Patch can store the following data:
* **Offset [Expression]**: The location in ROM that the data will be written to. Parameters may be used in the offset expression.
* **Data [List<Expression>]**: List of expressions that will evaluate to a list of bytes, which will be written to the location defined by the Offset attribute. Parameters may be used in each data expression.
* *OldData [List<Expression>]: List of expressions that will evaluate to a list of bytes. If old data is defined, the patch checks if the old data is still present before applying the patch. Old data is ignored if the offset expression uses parameters. Parameters may not be used in the old data expressions

# Expressions
Expressions are strings that get evaluated to a numeric value. This is done with NCalcSync, therefore, all NCalcSync expressions can be used. The Patch Offset and Patch Data attributes may reference parameters defined in the Tweaks Parameters list by using the parameter's Name attribute.  
For data lists that evaluate to byte arrays, larger values can be used per expression but all data larger than a byte will get truncated.  
NCalcSync supports Hex-Values if prefixed by `0x`

# Example
```json
{
  "Name": "Chozo Statue Flip",
  "Author": "Biospark",
  "Description": "Flips Chozo Statue",
  "Tags": ["ZM"],

  "Parameters": [
    {
      "Name": "spriteID",
      "DisplayName": "Sprite ID",
      "Description": "Sprite ID of the Chozo Statue that gets flipped"
    },
    {
      "Name": "flip",
      "DisplayName": "Direction",
      "Description": "0xDC for left, 0xD4 for right",
      "Type": "Selection",
      "Options": ["Left", "0xDC", "Right", "0xD4"]
    }
  ],

  "Patches": [
    {
      "Offset": "0x13C08 + (spriteID - 0x22) * 0x4",
      "Data": ["flip"]
    }
  ]
}
```