![](https://github.com/AlltechConsulting/ELP-Documentation/blob/master/images/set%20data.jpg)

The Set Data workflow block allows you to set values to certain form fields or variables. Multiple values can be set in one workflow block.  For example, if there are two forms on different containers that should contain the same information, and the data entered on one form should appear on the other form later in the process, you will identify the data “Source” and the “Destination” as dragged over from the data tree.  Once the workflow hits that Set Data block, the data will be pushed to the other form. 

The Set Data block can also be used to clear data. For example, if you configure different form sections to display based on the answer to a radio button question, you can also configure the system to clear the form sections if the radio button question is changed. 

![](https://github.com/AlltechConsulting/ELP-Documentation/blob/master/images/Set%20Data.png)

When adding a Set Data workflow block, you will identify if the operation is to set or to clear data. If it is to set data, then you must identify if it is setting a single field or a field in a list. If adding a single field, you will drag and drop the "Source" and "Destination" in the workflow block. If adding a list field, you may set any of the list items by identifying the "Source" and "Destination". The source may be another form field, or it may be another data type, such as a calculation, a variable, a code value, or a constant. 

When clearing data, you will identify if the operation is to clear a process, a form, a form list, a form field, a process list, or a process variable. After selecting the subtype to be cleared, the system will provide all the possibilities for that sub type in the "Operation" dropdown.  

Multiple data sets may be set or cleared with one "Set Data" workflow block. The "Order" column allows you to set the order of adding or clearing data. This is particularly useful if you have added several set/clear data operations in one block, and need to reorder them without deleting any operations.

