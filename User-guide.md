# User guide
## First steps
During installation, an icon is created on your desktop (and into start menu as well). Double click on that icon to run client

![](Images/userguide1.png)

By default you are not connected to any server. In order to connect, click on the top left button

![](Images/userguide2.png)

You must enter a valid ip adress (or hostname) into the connection dialog

![](Images/userguide3.png)

> Note: Login textbox is filled automatically with the current windows user

Now click on ***Connect*** button and wait until data is loaded

![](Images/userguide4.png)

There are two kinds of views in ePlanif:
* Employees views
* Activity type views

They can be accessed by the two tab pages below

![](Images/userguide5.png)

For the moment, you don't have any view created, so programm invites you to create new ones

![](Images/userguide6.png)

We will see how to create views in next chapters. Please note disconnect button: you can use it to close current connection.

![](Images/userguide7.png)

We will see how to create views in next chapters. 

## Toolbar and common commands
A toolbar gives you access to quick commands
![](Images/userguide8.png)
* a) Connect/Disconnect commands
* b) Return to the current week
* c) Refresh current view
* d) Go to previous week
* e) Go to next week
* f) Display less days
* g) Display more days
* h) Copy selected activities
* i) Cut selected activities
* j) Paste selected activities
* k) Delete selected activities
* l) Replicate selected activities
* m) Bulk delete activities
* n) Search for project number
* o) Open selected report
* p) Open administration window
* q) View/Hide logs
* r) Open about dialog

This commands will be detailled in next chapters

Moreover, you will have to edit a lot of lists into ePlanif. So you will often have to use the following controls
![](Images/userguide8b.png)

1. Add a new item into the list
1. Remove selected item(s) from the list
1. Edit selected item(s)

When you edit an item, some fields are mandatory. They are identified by a red star

![](Images/userguide11.png)

Other fields are optional. Their value can be cleared by clicking on the red cross button.

Some items cannot be permanently deleted from ePlanif for audit reasons. This items can be disabled instead. They will not be available for creating new activities, but will still be visible into the history of the planning (they appear striked out). 

![](Images/userguide8c.png)

> Note: A disabled item can be enabled again by clicking on the remove button

## ePlanif administration
ePlanif administration can be done from  [administration window](#toolbar-and-common-commands). This includes:
* Global settings: For instance, definition of all employees in the company
* Personal settings: For instance, user defined views

This window contains differents tabs. Dependending of your privileges, you may not see all of them. 

![](Images/userguide9.png)

### Employees administration
In this tab, you are able to create, rename or disable employees. Employees are used to schedule activities into the planning, they are not the same as [accounts](#accounts-administration). An employee cannot connect to ePlanif without a valid account. 

![](Images/userguide10.png)

Click on the [add button](#toolbar-and-common-commands) in order to create new employee

![](Images/userguide11.png)

An employee is defined by the following fields:
* First name
* Last name
* Country: This is used by ePlanif to identify public holydays for this user
* Max working hours by week: This is used by ePlanif to raise a visual alert when this employee works too many hours. When this field is empty, no alert will be raised.

Click on the [remove button](#toolbar-and-common-commands) in order to disable selected employee(s).
> Note: You cannot delete an employee.

### Layers administration
In this tab, you are able to create, rename or disable layers. Layers are used to organize activities into independent categories.
For instance you can define:
* A ***Job layer***, for professional activities
* A ***Personal tasks layer*** for personal activities

Activities defined into this two layers will not show up together and will not interfer. So an employee is able to create personal taks, whereas his manager is able to create professional taks. 

![](Images/userguide12.png)

Click on the [add button](#toolbar-and-common-commands) in order to create new layer

![](Images/userguide13.png)

An layer is defined by the following fields:
* Name
* Color

Click on the [remove button](#toolbar-and-common-commands) in order to disable selected layer(s).
> Note: You cannot delete a layer.

### Activity types administration
In this tab, you are able to create, rename or disable activity types. They are all kind of activities you can schedule into the planning. Activities are associated to a defined [layer](#layers-administration).

![](Images/userguide14.png)

Click on the [add button](#toolbar-and-common-commands) in order to create new activity type.

![](Images/userguide15.png)

An activity type is defined by the following fields:
* Name: This label will appear into the planning for each scheduled activity
* Background color: This will be used to fill activity into the planning
* Text color: Activities's label will be drawn with this color
* Layer: This kind of activity will be visible only when the corresponding [layer](#layers-administration) is selected into the employee view
* Minimum employees: This value is used by ePlanif to draw visual alerts when there is not enough resources allocated to this kind of activity. If this value is not filled, no alert will be raised

Click on the [remove button](#toolbar-and-common-commands) in order to disable selected item(s).
> Note: You cannot delete an activity type.

### Accounts administration
In this tab, you are able to create, rename or disable accounts. Accounts are used to connect and authenticate in ePlanif. A physical user can have an account into ePlanif, without being identified by an [employee](#employees-administration).

![](Images/userguide16.png)

Click on the [add button](#toolbar-and-common-commands) in order to create new account.

![](Images/userguide17.png)

An account is defined by the following fields:
* Login: This is windows user name's of the user. Domain users are identified in the format ***\domain\username***
* Employee: You can link an account to an [employee](#employees-administration). This setting allows an user to view/modify his personal activities
* Profile: This is used to assign corresponding privileges to this user


Click on the [remove button](#toolbar-and-common-commands) in order to disable selected account(s).
> Note: You cannot delete an account. Take care of don't disabling your own account :scream:

### Groups administration
In this tab, you are able to create, rename or delete groups. Groups are used to organize employees into a hierarchical way. Groups are also used to assign privileges to [profiles](#profiles-administration).

![](Images/userguide18.png)

> Note: Root group is a special group. It automatically contains all employees defined in the software

In the left pane, select parent group, then click on the [add button](#toolbar-and-common-commands) in order to create new sub group.

![](Images/userguide19.png)

A group is defined by his name only.

Click on the [remove button](#toolbar-and-common-commands) in order to delete selected group(s).
> Note: You cannot delete a group if it contains some employees. You cannot delete root group as well.

In the right pane, click on the [add button](#toolbar-and-common-commands) in order to add members to the selected group.

> Note: An employee can belong to several groups

![](Images/userguide20.png)

Click on the [remove button](#toolbar-and-common-commands) in order to delete selected member(s).

### Profiles administration
In this tab, you are able to create, rename or disable profiles. Profiles are used to set up application privileges and can be assigned to [accounts](#accounts-administration).

![](Images/userguide21.png)

> Note: Administrator is a special privilege. It automatically has access to all employees defined in the software, and it cannot be disabled.

In the left pane, click on the [add button](#toolbar-and-common-commands) in order to create new privilege.

![](Images/userguide22.png)

A privilege is defined by the following fields:
* Name
* Administrate employees: If this option is set, users will be able to add/update/delete employees
* Administrate activity types: If this option is set, users will be able to add/update/delete activity types and layers
* Administrate accounts: If this option is set, users will be able to add/update/delete accounts and privileges
* Can run reports: If this option is set, users will be able to run reports
* Self write access: If this option is set, users will be able to schedule his own activity. This option needs to link [account](accounts-administration) to an employee in order to work

Click on the [remove button](#toolbar-and-common-commands) in order to disable selected profile(s).
> Note: You cannot delete a profile.

In the right pane, click on the [add button](#toolbar-and-common-commands) in order to add groups to the selected profile.

![](Images/userguide23.png)

Click on the [remove button](#toolbar-and-common-commands) in order to remove selected group(s).

Click on the [edit button](#toolbar-and-common-commands) in order to edit privileges associated to this group.

![](Images/userguide24.png)

> Note: Group access is recursive. For instance, if group ***Simpsons*** is assigned to a privilege, child groups ***Parents*** and ***Children*** will be implicitly assigned to the same privilege

![](Images/userguide18.png)

> Note: Write access privilege is prioritary. 

For instance, if a profile contains group ***Simpsons*** with read only access, and group ***Children*** with write access:  
* ***Simpsons*** employees will be **read only**
* ***Parents*** employees will be **read only**
* ***Children*** employees will be **read/write**

If an employee belongs to both groups ***Simpsons*** and ***Children*** their activities will be writeable by this profile.

### Define employee views
In this tab, you are able to create, rename or delete custom views. Views are personal and defined per account.

![](Images/userguide25.png)

In the left pane, click on the [add button](#toolbar-and-common-commands) in order to create new view.

![](Images/userguide26.png)

A view is defined by his name only.

Click on the [remove button](#toolbar-and-common-commands) in order to delete selected view(s).
> Note: You cannot delete a view if it contains some employees

In the right pane, click on the [add button](#toolbar-and-common-commands) in order to add employees to the selected view.

> Note: An employee can belong to several views

![](Images/userguide27.png)

Click on the [remove button](#toolbar-and-common-commands) in order to remove selected employee(s) from the view.

### Define activity type views
In this tab, you are able to create, rename or delete custom views. Views are personal and defined per account.

![](Images/userguide28.png)

In the left pane, click on the [add button](#toolbar-and-common-commands) in order to create new view.

![](Images/userguide29.png)

A view is defined by his name only.

Click on the [remove button](#toolbar-and-common-commands) in order to delete selected view(s).
> Note: You cannot delete a view if it contains some activity types

In the right pane, click on the [add button](#toolbar-and-common-commands) in order to add activity types to the selected view.

> Note: An activity type can belong to several views

![](Images/userguide30.png)

Click on the [remove button](#toolbar-and-common-commands) in order to remove selected activity type(s) from the view.
