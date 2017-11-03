![](https://github.com/AlltechConsulting/ELP-Documentation/blob/master/images/process%20action.jpg)

A process action is a subset of workflow that can be created and used in multiple places throughout a status workflow. For example, if the workflow path splits based on a condition, but the same message and email should be triggered for both paths after a substatus change, then you could create the process action to contain both the message and the email. Then the process action could be dropped after both substatus changes, instead of duplicating the work on both branches.
Before dropping the process action workflow block, you must create the process action. See "[[Create a Process Action]]" for more detail.

![](https://github.com/AlltechConsulting/ELP-Documentation/blob/master/images/edit%20process%20action.png)

When adding a process action in a status workflow, the "Name" is required, and the "Description" is optional. You must also identify the existing "Process Action" from the dropdown of process actions created for the process. You may also optionally "Modify the Output Order" to change the position of the process action on the branches of the previous workflow block.