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

We will see how to create views in [next chapters](#define-employee-views). Please note disconnect button: you can use it to close current connection.

![](Images/userguide7.png)

## ePlanif client overview

ePlanif desktop application is composed of several parts. I will present this parts in the following chapters.

### Toolbar
Toolbar gives you access to quick commands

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

### Employees views

Major part of the application is used by the views. An employee view display activities of a selected subset of employees.

![](Images/userguide31.png)

An employee view contains some usefull information:

The topmost part of the view shows current week number followed by a list of days.

![](Images/userguide32.png)

>Note: You can display more than one week in a view, using buttons [f and g](#toolbar)

On the left, you can see list of displayed employees. This list can be [customized per view](#define-employee-views)

![](Images/userguide33.png)

This list gives you some additional information about activities

In the example bellow I can see that:
* Homer worked 15 hours during the week
* Homer is not allowed to work more than 15 hours (because it appears in red, see [Employees administration](#employees-administration))
* Homer's activities are read only (lock icon)

![](Images/userguide34.png)


Center of the view shows actual activities. Let's focus on one cell:
* Red exclamation mark indicates an error in the planning (here activities are overlapping)
* Purple bullet indicates that there is one activity defined in [purple layer](#layers-administration), for the same employee at the same time
* Yellow bullet indicates that there is one activity defined in [yellow layer](#layers-administration), for the same employee at the same time

![](Images/userguide35.png)

It is possible to swap layers using combo box in the tool box 

![](Images/userguide36.png)

If I swap to the purple layer the same cell renders this way:

![](Images/userguide37.png)

Now, I can see a gray bullet and the yellow bullet (corresponding to the different layers)

> Note: Exclamation mark is still visible because there is a mistake into the gray layer

You can see that every cell has a specific color. Cell's color is defined by the first activity of the cell. Is it very usefull to distinguish activities.

![](Images/userguide38.png)

### Activity type views

Activity type views are quite the same as employees view, except they shows activities grouped by activity type instead of employees.

![](Images/userguide39.png)

On the left, you can see list of displayed activity types. This list can be [customized per view](#define-activity-type-views)

![](Images/userguide40.png)

Inside a cell, you can get additional informations. In the example below, I can see that Marje's activity is read only (lock icon), and Liza's activity is read-write. Selected activities appear highlighted in blue

### List editing
ePlanif client contains list to edit. So you will often have to use the following controls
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
ePlanif administration can be done from  [administration window](#toolbar). This includes:
* Global settings: For instance, definition of all employees in the company
* Personal settings: For instance, user defined views

This window contains differents tabs. Dependending of your privileges, you may not see all of them. 

![](Images/userguide9.png)

### Employees administration
In this tab, you are able to create, rename or disable employees. Employees are used to schedule activities into the planning, they are not the same as [accounts](#accounts-administration). An employee cannot connect to ePlanif without a valid account. 

![](Images/userguide10.png)

Click on the [add button](#toolbar) in order to create new employee

![](Images/userguide11.png)

An employee is defined by the following fields:
* First name
* Last name
* Country: This is used by ePlanif to identify public holydays for this user
* Max working hours by week: This is used by ePlanif to raise a visual alert when this employee works too many hours. When this field is empty, no alert will be raised.

Click on the [remove button](#toolbar) in order to disable selected employee(s).
> Note: You cannot delete an employee.

### Layers administration
In this tab, you are able to create, rename or disable layers. Layers are used to organize activities into independent categories.
For instance you can define:
* A ***Job layer***, for professional activities
* A ***Personal tasks layer*** for personal activities

Activities defined into this two layers will not show up together and will not interfer. So an employee is able to create personal taks, whereas his manager is able to create professional taks. 

![](Images/userguide12.png)

Click on the [add button](#toolbar) in order to create new layer

![](Images/userguide13.png)

An layer is defined by the following fields:
* Name
* Color

Click on the [remove button](#toolbar) in order to disable selected layer(s).
> Note: You cannot delete a layer.

### Activity types administration
In this tab, you are able to create, rename or disable activity types. They are all kind of activities you can schedule into the planning. Activities are associated to a defined [layer](#layers-administration).

![](Images/userguide14.png)

Click on the [add button](#toolbar) in order to create new activity type.

![](Images/userguide15.png)

An activity type is defined by the following fields:
* Name: This label will appear into the planning for each scheduled activity
* Background color: This will be used to fill activity into the planning
* Text color: Activities's label will be drawn with this color
* Layer: This kind of activity will be visible only when the corresponding [layer](#layers-administration) is selected into the employee view
* Minimum employees: This value is used by ePlanif to draw visual alerts when there is not enough resources allocated to this kind of activity. If this value is not filled, no alert will be raised

Click on the [remove button](#toolbar) in order to disable selected item(s).
> Note: You cannot delete an activity type.

### Accounts administration
In this tab, you are able to create, rename or disable accounts. Accounts are used to connect and authenticate in ePlanif. A physical user can have an account into ePlanif, without being identified by an [employee](#employees-administration).

![](Images/userguide16.png)

Click on the [add button](#toolbar) in order to create new account.

![](Images/userguide17.png)

An account is defined by the following fields:
* Login: This is windows user name's of the user. Domain users are identified in the format ***\domain\username***
* Employee: You can link an account to an [employee](#employees-administration). This setting allows an user to view/modify his personal activities
* Profile: This is used to assign corresponding privileges to this user


Click on the [remove button](#toolbar) in order to disable selected account(s).
> Note: You cannot delete an account. Take care of don't disabling your own account :scream:

### Groups administration
In this tab, you are able to create, rename or delete groups. Groups are used to organize employees into a hierarchical way. Groups are also used to assign privileges to [profiles](#profiles-administration).

![](Images/userguide18.png)

> Note: Root group is a special group. It automatically contains all employees defined in the software

In the left pane, select parent group, then click on the [add button](#toolbar) in order to create new sub group.

![](Images/userguide19.png)

A group is defined by his name only.

Click on the [remove button](#toolbar) in order to delete selected group(s).
> Note: You cannot delete a group if it contains some employees. You cannot delete root group as well.

In the right pane, click on the [add button](#toolbar) in order to add members to the selected group.

> Note: An employee can belong to several groups

![](Images/userguide20.png)

Click on the [remove button](#toolbar) in order to delete selected member(s).

### Profiles administration
In this tab, you are able to create, rename or disable profiles. Profiles are used to set up application privileges and can be assigned to [accounts](#accounts-administration).

![](Images/userguide21.png)

> Note: Administrator is a special privilege. It automatically has access to all employees defined in the software, and it cannot be disabled.

In the left pane, click on the [add button](#toolbar) in order to create new privilege.

![](Images/userguide22.png)

A privilege is defined by the following fields:
* Name
* Administrate employees: If this option is set, users will be able to add/update/delete employees
* Administrate activity types: If this option is set, users will be able to add/update/delete activity types and layers
* Administrate accounts: If this option is set, users will be able to add/update/delete accounts and privileges
* Can run reports: If this option is set, users will be able to run reports
* Self write access: If this option is set, users will be able to schedule his own activity. This option needs to link [account](accounts-administration) to an employee in order to work

Click on the [remove button](#toolbar) in order to disable selected profile(s).
> Note: You cannot delete a profile.

In the right pane, click on the [add button](#toolbar) in order to add groups to the selected profile.

![](Images/userguide23.png)

Click on the [remove button](#toolbar) in order to remove selected group(s).

Click on the [edit button](#toolbar) in order to edit privileges associated to this group.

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

In the left pane, click on the [add button](#toolbar) in order to create new view.

![](Images/userguide26.png)

A view is defined by his name only.

Click on the [remove button](#toolbar) in order to delete selected view(s).
> Note: You cannot delete a view if it contains some employees

In the right pane, click on the [add button](#toolbar) in order to add employees to the selected view.

> Note: An employee can belong to several views

![](Images/userguide27.png)

Click on the [remove button](#toolbar) in order to remove selected employee(s) from the view.

### Define activity type views
In this tab, you are able to create, rename or delete custom views. Views are personal and defined per account.

![](Images/userguide28.png)

In the left pane, click on the [add button](#toolbar) in order to create new view.

![](Images/userguide29.png)

A view is defined by his name only.

Click on the [remove button](#toolbar) in order to delete selected view(s).
> Note: You cannot delete a view if it contains some activity types

In the right pane, click on the [add button](#toolbar) in order to add activity types to the selected view.

> Note: An activity type can belong to several views

![](Images/userguide30.png)

Click on the [remove button](#toolbar) in order to remove selected activity type(s) from the view.

## Managing activities
### Selection handling
You can select activities by clicking on them. You must hold ***control key*** for multi selection.

![](Images/userguide42.png)

>Note: You can click on row header to select full row, or on column header to selected full column

When activities are selectde you can perform some actions:
* Copy: Pressing ***Ctrl+C*** or using [button h](#toolbar) from toolbar
* Cut: Pressing ***Ctrl+X*** or using [button i](#toolbar) from toolbar
* Delete: Pressing ***Del*** or using [button k](#toolbar) from toolbar

In order to paste activities, you must select a destination cell. 

![](Images/userguide43.png)

Selected cells appear highlighted in blue.

Then you can press ***Ctrl+V*** or click on [button j](#toolbar) from toolbar

### Create/Edit activities
In order to edit an existing activities, select one or more activities, then click again on them. An edit window pops up.

![](Images/userguide44.png)

In case of multi selection, some fields appears grayed out. It is because the value if not the same for every selected items. Click on the pencil icon in order to select a common value for all of them.

![](Images/userguide45.png)

In order to create new activity select a cell, then click anywhere on this cell again.

The same edit window will pop up. Click on ***OK*** button to validate creation, or on ***Cancel*** button.

### Replicate activities
It is possible to replicate some activities during a long period of time automatically. Select activities you want to replicate into the current view, then click on [button l](#toolbar)

![](Images/userguide46.png)

Select an ending date for replication, and choose if you want to skip public holydays. Then click on ***OK*** button to start replication.

All selected activities will be copied until the selected date.

### Bulk delete activities
It is possible to bulk delete activities. Click on [button m](#toolbar)

![](Images/userguide47.png)

Select dates range and choose an employee. Then click on ***OK*** button to start.

All employee's activities between selected dates will be deleted.

### Search into activities
It is possible to search project numbers of remedy references into activities. Click on [button n](#toolbar)

![](Images/userguide48.png)

Enter the value to search for. Then click on ***Find next*** button to find next occurence.

If a matching item is found in the current view, it will be focused.

>Note: You can press button several times to parse all matching items

A popup window will raise when no more items are found.

![](Images/userguide49.png)

### Run reports
ePlanif uses SQL reporting services in order to run reports. From the toolbar, select report you want to show ![](Images/userguide50.png) then click on the [button o](#toolbar)

Report widow will pop up. Content of this window depends of the reports you have created into reporting server.

>Note: ePlanif doesn't embed any report by default. You must create your own reports

ePlanif read all availlable reports located into folder ***ePlanif_Reports***

![](Images/userguide51.png)

So you can place your custom reports here

![](Images/userguide52.png)