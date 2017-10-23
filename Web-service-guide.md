# IePlanifService
**Assembly:** ePlanifServerLib  
**Namespace:** ePlanifServerLib  
## GetEmployeesAsync
### Syntax
GetEmployeesAsync()
### Summary
Returns a list of employees
### Parameters
None
### Returns
An enumeration of employees, or null in case of error
## CreateEmployeeAsync
### Syntax
CreateEmployeeAsync(_ePlanifModelsLib.Employee_)
### Summary
Create a new employee
### Parameters
* Item: Employee you want to create
### Returns
Unique ID of the created employee, or -1 in case of failure
## UpdateEmployeeAsync
### Syntax
UpdateEmployeeAsync(_ePlanifModelsLib.Employee_)
### Summary
Update an existing employee
### Parameters
* Item: Employee you want to update. EmployeeID value must be set
### Returns
True in case of success, or false in case of failure
## GetPhotosAsync
### Syntax
GetPhotosAsync(_System.Int32_)
### Summary
Returns a list of photos
### Parameters
None
### Returns
An enumeration of photos, or null in case of error
## CreatePhotoAsync
### Syntax
CreatePhotoAsync(_ePlanifModelsLib.Photo_)
### Summary
Create a new photo
### Parameters
* Item: Photo you want to create
### Returns
Unique ID of the created photo, or -1 in case of failure
## UpdatePhotoAsync
### Syntax
UpdatePhotoAsync(_ePlanifModelsLib.Photo_)
### Summary
Update an existing photo
### Parameters
* Item: Photo you want to update. PhotoID value must be set
### Returns
True in case of success, or false in case of failure
## DeletePhotoAsync
### Syntax
DeletePhotoAsync(_System.Int32_)
### Summary
Delete an existing photo
### Parameters
* ItemID: Photo's unique ID
### Returns
True in case of success, or false in case of failure
## GetActivityTypesAsync
### Syntax
GetActivityTypesAsync()
### Summary
Returns a list of activity types
### Parameters
None
### Returns
An enumeration of activity types, or null in case of error
## CreateActivityTypeAsync
### Syntax
CreateActivityTypeAsync(_ePlanifModelsLib.ActivityType_)
### Summary
Create a new activity type
### Parameters
* Item: Activity type you want to create
### Returns
Unique ID of the created activity type, or -1 in case of failure
## UpdateActivityTypeAsync
### Syntax
UpdateActivityTypeAsync(_ePlanifModelsLib.ActivityType_)
### Summary
Update an existing activity type
### Parameters
* Item: Activity type you want to update. ActivityTypeID value must be set
### Returns
True in case of success, or false in case of failure
## GetProfilesAsync
### Syntax
GetProfilesAsync()
### Summary
Returns a list of profiles
### Parameters
None
### Returns
An enumeration of profiles, or null in case of error
## CreateProfileAsync
### Syntax
CreateProfileAsync(_ePlanifModelsLib.Profile_)
### Summary
Create a new profile
### Parameters
* Item: Profile you want to create
### Returns
Unique ID of the created profile, or -1 in case of failure
## UpdateProfileAsync
### Syntax
UpdateProfileAsync(_ePlanifModelsLib.Profile_)
### Summary
Update an existing profile
### Parameters
* Item: Profile you want to update. ProfileID value must be set
### Returns
True in case of success, or false in case of failure
## GetActivitiesAsync
### Syntax
GetActivitiesAsync(_System.DateTime_)
### Summary
Returns a list of activities
### Parameters
None
### Returns
An enumeration of activities, or null in case of error
## CreateActivityAsync
### Syntax
CreateActivityAsync(_ePlanifModelsLib.Activity_)
### Summary
Create a new activity
### Parameters
* Item: Activity you want to create
### Returns
Unique ID of the created activity, or -1 in case of failure
## UpdateActivityAsync
### Syntax
UpdateActivityAsync(_ePlanifModelsLib.Activity_)
### Summary
Update an existing activity
### Parameters
* Item: Activity you want to update. ActivityID value must be set
### Returns
True in case of success, or false in case of failure
## DeleteActivityAsync
### Syntax
DeleteActivityAsync(_System.Int32_)
### Summary
Delete an existing activity
### Parameters
* ItemID: Activity's unique ID
### Returns
True in case of success, or false in case of failure
## BulkDeleteActivitiesAsync
### Syntax
BulkDeleteActivitiesAsync(_System.DateTime_, _System.DateTime_, _System.Int32_)
### Summary
Bulk delete activities between given dates, for the specified employee
### Parameters
* StartDate: Delete from this date
* EndDate: Delete to this date
* EmployeeID: Unique employee's ID
### Returns
True in case of success, or false in case of failure
## GetGroupMembersAsync
### Syntax
GetGroupMembersAsync(_System.Int32_)
### Summary
Returns a list of group members
### Parameters
* GroupID: Unique ID of the group
### Returns
An enumeration of group members, or null in case of error
## CreateGroupMemberAsync
### Syntax
CreateGroupMemberAsync(_ePlanifModelsLib.GroupMember_)
### Summary
Create a new group member
### Parameters
* Item: Group member you want to create
### Returns
Unique ID of the created group member, or -1 in case of failure
## DeleteGroupMemberAsync
### Syntax
DeleteGroupMemberAsync(_System.Int32_)
### Summary
Delete an existing group member
### Parameters
* ItemID: Group member's unique ID
### Returns
True in case of success, or false in case of failure
## GetGrantsAsync
### Syntax
GetGrantsAsync(_System.Int32_)
### Summary
Returns a list of profile grants
### Parameters
* GroupID: Unique ID of the profile
### Returns
An enumeration of profile grants, or null in case of error
## CreateGrantAsync
### Syntax
CreateGrantAsync(_ePlanifModelsLib.Grant_)
### Summary
Create a new grant
### Parameters
* Item: Grant you want to create
### Returns
Unique ID of the created grant, or -1 in case of failure
## DeleteGrantAsync
### Syntax
DeleteGrantAsync(_System.Int32_)
### Summary
Delete an existing grant
### Parameters
* ItemID: Grant's unique ID
### Returns
True in case of success, or false in case of failure
## UpdateGrantAsync
### Syntax
UpdateGrantAsync(_ePlanifModelsLib.Grant_)
### Summary
Update an existing grant
### Parameters
* Item: Grant you want to update. GrantID value must be set
### Returns
True in case of success, or false in case of failure
## GetGroupsAsync
### Syntax
GetGroupsAsync()
### Summary
Returns a list of groups
### Parameters
None
### Returns
An enumeration of groups, or null in case of error
## CreateGroupAsync
### Syntax
CreateGroupAsync(_ePlanifModelsLib.Group_)
### Summary
Create a new group
### Parameters
* Item: Group you want to create
### Returns
Unique ID of the created group, or -1 in case of failure
## DeleteGroupAsync
### Syntax
DeleteGroupAsync(_System.Int32_)
### Summary
Delete an existing group
### Parameters
* ItemID: Group's unique ID
### Returns
True in case of success, or false in case of failure
## UpdateGroupAsync
### Syntax
UpdateGroupAsync(_ePlanifModelsLib.Group_)
### Summary
Update an existing group
### Parameters
* Item: Group you want to update. GroupID value must be set
### Returns
True in case of success, or false in case of failure
## GetAccountsAsync
### Syntax
GetAccountsAsync()
### Summary
Returns a list of accounts
### Parameters
None
### Returns
An enumeration of accounts, or null in case of error
## CreateAccountAsync
### Syntax
CreateAccountAsync(_ePlanifModelsLib.Account_)
### Summary
Create a new account
### Parameters
* Item: Account you want to create
### Returns
Unique ID of the created account, or -1 in case of failure
## UpdateAccountAsync
### Syntax
UpdateAccountAsync(_ePlanifModelsLib.Account_)
### Summary
Update an existing account
### Parameters
* Item: Account you want to update. AccountID value must be set
### Returns
True in case of success, or false in case of failure
## GetCurrentAccountAsync
### Syntax
GetCurrentAccountAsync()
### Summary
Returns current calling account information
### Parameters
None
### Returns
An account, or null in case of error
## GetCurrentProfileAsync
### Syntax
GetCurrentProfileAsync()
### Summary
Returns current calling profile information
### Parameters
None
### Returns
A profile, or null in case of error
## GetOptionAsync
### Syntax
GetOptionAsync()
### Summary
Returns option for the current account
### Parameters
None
### Returns
An option, or null in case of error
## UpdateOptionAsync
### Syntax
UpdateOptionAsync(_ePlanifModelsLib.Option_)
### Summary
Update an existing option
### Parameters
* Item: Option you want to update. OptionID value must be set
### Returns
True in case of success, or false in case of failure
## GetLayersAsync
### Syntax
GetLayersAsync()
### Summary
Returns a list of layers
### Parameters
None
### Returns
An enumeration of layers, or null in case of error
## CreateLayerAsync
### Syntax
CreateLayerAsync(_ePlanifModelsLib.Layer_)
### Summary
Create a new layer
### Parameters
* Item: Layer you want to create
### Returns
Unique ID of the created layer, or -1 in case of failure
## UpdateLayerAsync
### Syntax
UpdateLayerAsync(_ePlanifModelsLib.Layer_)
### Summary
Update an existing layer
### Parameters
* Item: Layer you want to update. LayerID value must be set
### Returns
True in case of success, or false in case of failure
## GetEmployeeViewsAsync
### Syntax
GetEmployeeViewsAsync()
### Summary
Returns a list of employee views for the current account
### Parameters
None
### Returns
An enumeration of employee views, or null in case of error
## CreateEmployeeViewAsync
### Syntax
CreateEmployeeViewAsync(_ePlanifModelsLib.EmployeeView_)
### Summary
Create a new employee view
### Parameters
* Item: Employee view you want to create
### Returns
Unique ID of the created employee view, or -1 in case of failure
## DeleteEmployeeViewAsync
### Syntax
DeleteEmployeeViewAsync(_System.Int32_)
### Summary
Delete an existing employee view
### Parameters
* ItemID: Employee view's unique ID
### Returns
True in case of success, or false in case of failure
## UpdateEmployeeViewAsync
### Syntax
UpdateEmployeeViewAsync(_ePlanifModelsLib.EmployeeView_)
### Summary
Update an existing employee view
### Parameters
* Item: Employee view you want to update. EmployeeViewID value must be set
### Returns
True in case of success, or false in case of failure
## GetActivityTypeViewsAsync
### Syntax
GetActivityTypeViewsAsync()
### Summary
Returns a list of activity type views for the current account
### Parameters
None
### Returns
An enumeration of activity type views, or null in case of error
## CreateActivityTypeViewAsync
### Syntax
CreateActivityTypeViewAsync(_ePlanifModelsLib.ActivityTypeView_)
### Summary
Create a new activity type view
### Parameters
* Item: Activity type view you want to create
### Returns
Unique ID of the created activity type view, or -1 in case of failure
## DeleteActivityTypeViewAsync
### Syntax
DeleteActivityTypeViewAsync(_System.Int32_)
### Summary
Delete an existing activity type
### Parameters
* ItemID: Activity type's unique ID
### Returns
True in case of success, or false in case of failure
## UpdateActivityTypeViewAsync
### Syntax
UpdateActivityTypeViewAsync(_ePlanifModelsLib.ActivityTypeView_)
### Summary
Update an existing activity type view
### Parameters
* Item: Activity type view you want to update. ActivityTypeViewID value must be set
### Returns
True in case of success, or false in case of failure
## GetEmployeeViewMembersAsync
### Syntax
GetEmployeeViewMembersAsync(_System.Int32_)
### Summary
Returns a list of employee view members
### Parameters
* ViewID: Unique ID of the view
### Returns
An enumeration of employee view members, or null in case of error
## CreateEmployeeViewMemberAsync
### Syntax
CreateEmployeeViewMemberAsync(_ePlanifModelsLib.EmployeeViewMember_)
### Summary
Create a new employee view member
### Parameters
* Item: Employee view member you want to create
### Returns
Unique ID of the created employee view member, or -1 in case of failure
## DeleteEmployeeViewMemberAsync
### Syntax
DeleteEmployeeViewMemberAsync(_System.Int32_)
### Summary
Delete an existing employee view
### Parameters
* ItemID: Employee view's unique ID
### Returns
True in case of success, or false in case of failure
## GetActivityTypeViewMembersAsync
### Syntax
GetActivityTypeViewMembersAsync(_System.Int32_)
### Summary
Returns a list of activity type view members
### Parameters
* ViewID: Unique ID of the view
### Returns
An enumeration of activity type view members, or null in case of error
## CreateActivityTypeViewMemberAsync
### Syntax
CreateActivityTypeViewMemberAsync(_ePlanifModelsLib.ActivityTypeViewMember_)
### Summary
Create a new activity type view member
### Parameters
* Item: Activity type view member you want to create
### Returns
Unique ID of the created activity type view member, or -1 in case of failure
## DeleteActivityTypeViewMemberAsync
### Syntax
DeleteActivityTypeViewMemberAsync(_System.Int32_)
### Summary
Delete an existing activity type view
### Parameters
* ItemID: Activity type view's unique ID
### Returns
True in case of success, or false in case of failure
## HasWriteAccessToEmployeeAsync
###