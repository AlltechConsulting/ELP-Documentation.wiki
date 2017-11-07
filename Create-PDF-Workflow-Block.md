![](https://github.com/AlltechConsulting/ELP-Documentation/blob/master/images/create%20pdf.jpg)

The create pdf workflow block is used where the system should generate a pdf.  

![](https://github.com/AlltechConsulting/ELP-Documentation/blob/master/images/Edit%20Create%20pdf.png)

When adding a "Create PDF" workflow block, the "Name" is required and the "Description" is optional. 

The "Generated PDF Filename" is the name that will appear in the "Manage Documents" grid to system users. It is not required but will be helpful information for system users in identifying the type of document.

The "Generated PDF Document Type" is a dropdown of all the document configurations available for the process. The document configurations must be created for the process before they will appear in this dropdown.

The toggle to "Initiate Download of Generated PDF" gives you the option to have the system generate and open the pdf in a separate window, once it hits that step in the workflow.

The "Select Watermark" provides the option to add a watermark to the generated pdf.  The watermark must be set up as a process action first before it can be set in the "Create PDF" workflow block. 

The dotted rectangle is a location where the generated pdf will be saved. For example, you could create a variable for the "approved pdfs" and drag that into the destination area. So once the document is generated, it will be pushed to a variable, where it may be accessed later.

Last, the system provides the option to combine multiple sources of documents together to generate a pdf. The "Add PDF Section" 


COME BACK
