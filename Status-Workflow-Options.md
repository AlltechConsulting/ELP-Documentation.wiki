# Contents
|  Workflow Option                  |  Workflow Option                  |  Workflow Option                |
| --------------------------------- | :-------------------------        |:----------------------          |
| [Workflow State](#workflow-state) | [User Action](#user-action)       | [Condition](#condition)         |
| [Message](#message)               | [Process Action](#process-action) | [System Action](#system-action) |
| [Set Data](#set-data)             | [Calculate](#calculate)           | [Create PDF](#create-pdf)       | 
| [Send Email](#send-email)         | [Validate](#validate)             | [Assign Claim](#assign-claim)   |
| [Copy](#copy)                     | [Goto State](#goto-state)         | [Goto](#goto)                   |
| [Status Change](#status-change)   | [Book](#book)                     | [Unbook](#unbook)               | 
| [Import XLSX](#import-xlsx)       |

When updating a status workflow, there are several drag and drop options to identify the flow of actions for the status. There is a specific order for the workflow options, as identified below. When dragging a new icon into the workflow, the system will indicate that the icon order is unacceptable by displaying a red bar beneath the existing icon. 

# Acceptable Order of Workflow Icons



See the contents section above for links to an explanation of each status workflow option.

# Workflow State

States are substatuses that can be used to further breakdown the workflow of each status and the security permissions of the process. When adding or editing a state, the "Name" is required and a "Description" is optional. You may also "Modify the Output Order" of the state, to indicate on which branch the state should be ordered in the workflow.

![](https://github.com/AlltechConsulting/ELP-Documentation/blob/master/images/Workflow%20State.png)