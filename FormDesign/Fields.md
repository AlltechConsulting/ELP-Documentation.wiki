Fields are used in the system to allow for the input of data by users. They are contained within [[Form Sections|Form Sections]].

<!-- TOC -->

- [Options](#options)
    - [Advanced Options](#advanced-options)
            - [Settings](#settings)
    - [Default Values](#default-values)
            - [Settings](#settings-1)
    - [Security Matrix](#security-matrix)
            - [Settings](#settings-2)
    - [Validation](#validation)
            - [Settings](#settings-3)

<!-- /TOC -->

# Options
![](https://github.com/AlltechConsulting/ELP-Documentation/raw/master/images/Forms/Fields/FieldOptions.png)

* Label - The label that is used to indicate what the field is used for.
* Types of Fields - Fields can be configured to be one of over 40 different types in the system. Among the most frequently used are Textboxes, Date, Dropdowns, and Document Uploads.
_[[More information on field types|field types]]_
* Is Indexed - Indicates if the field is indexed. _[More Information on Indexing](Indexing)_

## Advanced Options
![](https://github.com/AlltechConsulting/ELP-Documentation/raw/master/images/Forms/Fields/FieldAdvancedOptions.png)

#### Settings
* Description - This allows you to set the description of the field.
* Show Description - This optionally allows you to select if the description should be displayed as a question mark with a tooltip that shows the description.
* Display Condition - The [Condition](Condition) that controls if the field will be displayed or hidden.
* Readonly Condition - The [Condition](Condition) that controls if the field will be readonly or editable.
* Exclude from Saves - Indicates if the field will not be saved on changed.
* Is Process Name - Indicates if the field is the [[Process Name]].
* Placeholder - Allows for the configuration of the html5 placeholder tag to be used in the field.
* Process Action on Change -  Allows for the selection of a [[Process Action]] when the value of the field is changed.
* Show History - Indicates if a link should be displayed that shows the history of the fields values.

## Default Values
Default values allow for a field's value to be set by a [calcuation](calculation) that is run based on a [condition's](condition) value and optionally a [[security matrix]].

![](https://github.com/AlltechConsulting/ELP-Documentation/raw/master/images/Forms/Fields/DefaultValueOptions.png)

#### Settings
* Default Value Calculation - The [calculation](calculation) that will be used to set a value in the field.
* Default Value Condition - The [condition](condition) that will be run to see if the default calculation.
* Implement Default Value Security Matrix - Indicates if a [[security matrix]] should be used to evaluate if the default value calculation should be run.
* Default Value Security Matrix - The [[security matrix]] that should be used to evaluate if the default value calculation should be run. 
## Security Matrix
Allows for the selection of a security matrix to be used to hide or show the field.
![](https://github.com/AlltechConsulting/ELP-Documentation/raw/master/images/Forms/Fields/SecurityMatrixOptions.png)

#### Settings
* Implement Field Level Security - Indicates if the field should have a security matrix for it to be hidden on shown.
## Validation
Allows for the setting of various options to include validation logic for the field being configured.

![](https://github.com/AlltechConsulting/ELP-Documentation/raw/master/images/Forms/Fields/ValidationOptions.png)

#### Settings
* Required - Indicates if the field is required or not.
* Disallow Empty Value - Indicates if the field will disallow empty values.
* Max Length - Indicates the max length of field.
* UI Mask Pattern -
* Include Mask in Date -
* Regex Pattern - Allows for the setting of a regular expression that will be evaluated on the value of the field.
* Regular Expression Failure Message - The message displayed to the user if the regular expression is failed.