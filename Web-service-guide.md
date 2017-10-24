# IePlanifService
**Defined in assembly**: ePlanifServerLib, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null  
**Namespace**: ePlanifServerLib  
## Summary
ePlanif main contract
## Methods  
1. [GetEmployeesAsync](#GetEmployeesAsync)
1. [CreateEmployeeAsync](#CreateEmployeeAsync)
1. [UpdateEmployeeAsync](#UpdateEmployeeAsync)
1. [GetPhotosAsync](#GetPhotosAsync)
1. [CreatePhotoAsync](#CreatePhotoAsync)
1. [UpdatePhotoAsync](#UpdatePhotoAsync)
1. [DeletePhotoAsync](#DeletePhotoAsync)
1. [GetActivityTypesAsync](#GetActivityTypesAsync)
1. [CreateActivityTypeAsync](#CreateActivityTypeAsync)
1. [UpdateActivityTypeAsync](#UpdateActivityTypeAsync)
1. [GetProfilesAsync](#GetProfilesAsync)
1. [CreateProfileAsync](#CreateProfileAsync)
1. [UpdateProfileAsync](#UpdateProfileAsync)
1. [GetActivitiesAsync](#GetActivitiesAsync)
1. [CreateActivityAsync](#CreateActivityAsync)
1. [UpdateActivityAsync](#UpdateActivityAsync)
1. [DeleteActivityAsync](#DeleteActivityAsync)
1. [BulkDeleteActivitiesAsync](#BulkDeleteActivitiesAsync)
1. [GetGroupMembersAsync](#GetGroupMembersAsync)
1. [CreateGroupMemberAsync](#CreateGroupMemberAsync)
1. [DeleteGroupMemberAsync](#DeleteGroupMemberAsync)
1. [GetGrantsAsync](#GetGrantsAsync)
1. [CreateGrantAsync](#CreateGrantAsync)
1. [DeleteGrantAsync](#DeleteGrantAsync)
1. [UpdateGrantAsync](#UpdateGrantAsync)
1. [GetGroupsAsync](#GetGroupsAsync)
1. [CreateGroupAsync](#CreateGroupAsync)
1. [DeleteGroupAsync](#DeleteGroupAsync)
1. [UpdateGroupAsync](#UpdateGroupAsync)
1. [GetAccountsAsync](#GetAccountsAsync)
1. [CreateAccountAsync](#CreateAccountAsync)
1. [UpdateAccountAsync](#UpdateAccountAsync)
1. [GetCurrentAccountAsync](#GetCurrentAccountAsync)
1. [GetCurrentProfileAsync](#GetCurrentProfileAsync)
1. [GetOptionAsync](#GetOptionAsync)
1. [UpdateOptionAsync](#UpdateOptionAsync)
1. [GetLayersAsync](#GetLayersAsync)
1. [CreateLayerAsync](#CreateLayerAsync)
1. [UpdateLayerAsync](#UpdateLayerAsync)
1. [GetEmployeeViewsAsync](#GetEmployeeViewsAsync)
1. [CreateEmployeeViewAsync](#CreateEmployeeViewAsync)
1. [DeleteEmployeeViewAsync](#DeleteEmployeeViewAsync)
1. [UpdateEmployeeViewAsync](#UpdateEmployeeViewAsync)
1. [GetActivityTypeViewsAsync](#GetActivityTypeViewsAsync)
1. [CreateActivityTypeViewAsync](#CreateActivityTypeViewAsync)
1. [DeleteActivityTypeViewAsync](#DeleteActivityTypeViewAsync)
1. [UpdateActivityTypeViewAsync](#UpdateActivityTypeViewAsync)
1. [GetEmployeeViewMembersAsync](#GetEmployeeViewMembersAsync)
1. [CreateEmployeeViewMemberAsync](#CreateEmployeeViewMemberAsync)
1. [DeleteEmployeeViewMemberAsync](#DeleteEmployeeViewMemberAsync)
1. [GetActivityTypeViewMembersAsync](#GetActivityTypeViewMembersAsync)
1. [CreateActivityTypeViewMemberAsync](#CreateActivityTypeViewMemberAsync)
1. [DeleteActivityTypeViewMemberAsync](#DeleteActivityTypeViewMemberAsync)
1. [HasWriteAccessToEmployeeAsync](#HasWriteAccessToEmployeeAsync)
1. [HasWriteAccessToActivityAsync](#HasWriteAccessToActivityAsync)
# GetEmployeesAsync
## Syntax
```csharp
Task<IEnumerable<Employee>> GetEmployeesAsync()
```
## Summary
Returns a list of employees
## Parameters
None
## Returns
An enumeration of employees, or null in case of error
# CreateEmployeeAsync
## Syntax
```csharp
Task<int> CreateEmployeeAsync(Employee Item)
```
## Summary
Create a new employee
## Parameters
* _Item_: Employee you want to create
## Returns
Unique ID of the created employee, or -1 in case of failure
# UpdateEmployeeAsync
## Syntax
```csharp
Task<bool> UpdateEmployeeAsync(Employee Item)
```
## Summary
Update an existing employee
## Parameters
* _Item_: Employee you want to update. EmployeeID value must be set
## Returns
True in case of success, or false in case of failure
# GetPhotosAsync
## Syntax
```csharp
Task<IEnumerable<Photo>> GetPhotosAsync(int EmployeeID)
```
## Summary
Returns a list of photos of a given employee
## Parameters
* _EmployeeID_: Unique employee's ID
## Returns
An enumeration of photos, or null in case of error
# CreatePhotoAsync
## Syntax
```csharp
Task<int> CreatePhotoAsync(Photo Item)
```
## Summary
Create a new photo
## Parameters
* _Item_: Photo you want to create
## Returns
Unique ID of the created photo, or -1 in case of failure
# UpdatePhotoAsync
## Syntax
```csharp
Task<bool> UpdatePhotoAsync(Photo Item)
```
## Summary
Update an existing photo
## Parameters
* _Item_: Photo you want to update. PhotoID value must be set
## Returns
True in case of success, or false in case of failure
# DeletePhotoAsync
## Syntax
```csharp
Task<bool> DeletePhotoAsync(int ItemID)
```
## Summary
Delete an existing photo
## Parameters
* _ItemID_: Photo's unique ID
## Returns
True in case of success, or false in case of failure
# GetActivityTypesAsync
## Syntax
```csharp
Task<IEnumerable<ActivityType>> GetActivityTypesAsync()
```
## Summary
Returns a list of activity types
## Parameters
None
## Returns
An enumeration of activity types, or null in case of error
# CreateActivityTypeAsync
## Syntax
```csharp
Task<int> CreateActivityTypeAsync(ActivityType Item)
```
## Summary
Create a new activity type
## Parameters
* _Item_: Activity type you want to create
## Returns
Unique ID of the created activity type, or -1 in case of failure
# UpdateActivityTypeAsync
## Syntax
```csharp
Task<bool> UpdateActivityTypeAsync(ActivityType Item)
```
## Summary
Update an existing activity type
## Parameters
* _Item_: Activity type you want to update. ActivityTypeID value must be set
## Returns
True in case of success, or false in case of failure
# GetProfilesAsync
## Syntax
```csharp
Task<IEnumerable<Profile>> GetProfilesAsync()
```
## Summary
Returns a list of profiles
## Parameters
None
## Returns
An enumeration of profiles, or null in case of error
# CreateProfileAsync
## Syntax
```csharp
Task<int> CreateProfileAsync(Profile Item)
```
## Summary
Create a new profile
## Parameters
* _Item_: Profile you want to create
## Returns
Unique ID of the created profile, or -1 in case of failure
# UpdateProfileAsync
## Syntax
```csharp
Task<bool> UpdateProfileAsync(Profile Item)
```
## Summary
Update an existing profile
## Parameters
* _Item_: Profile you want to update. ProfileID value must be set
## Returns
True in case of success, or false in case of failure
# GetActivitiesAsync
## Syntax
```csharp
Task<IEnumerable<Activity>> GetActivitiesAsync(DateTime Date)
```
## Summary
Returns a list of activities
## Parameters
* _Date_: DateTime
## Returns
An enumeration of activities, or null in case of error
# CreateActivityAsync
## Syntax
```csharp
Task<int> CreateActivityAsync(Activity Item)
```
## Summary
Create a new activity
## Parameters
* _Item_: Activity you want to create
## Returns
Unique ID of the created activity, or -1 in case of failure
# UpdateActivityAsync
## Syntax
```csharp
Task<bool> UpdateActivityAsync(Activity Item)
```
## Summary
Update an existing activity
## Parameters
* _Item_: Activity you want to update. ActivityID value must be set
## Returns
True in case of success, or false in case of failure
# DeleteActivityAsync
## Syntax
```csharp
Task<bool> DeleteActivityAsync(int ItemID)
```
## Summary
Delete an existing activity
## Parameters
* _ItemID_: Activity's unique ID
## Returns
True in case of success, or false in case of failure
# BulkDeleteActivitiesAsync
## Syntax
```csharp
Task<bool> BulkDeleteActivitiesAsync(DateTime StartDate, DateTime EndDate, int EmployeeID)
```
## Summary
Bulk delete activities between given dates, for the specified employee
## Parameters
* _StartDate_: Delete from this date
* _EndDate_: Delete to this date
* _EmployeeID_: Unique employee's ID
## Returns
True in case of success, or false in case of failure
# GetGroupMembersAsync
## Syntax
```csharp
Task<IEnumerable<GroupMember>> GetGroupMembersAsync(int GroupID)
```
## Summary
Returns a list of group members
## Parameters
* _GroupID_: Unique ID of the group
## Returns
An enumeration of group members, or null in case of error
# CreateGroupMemberAsync
## Syntax
```csharp
Task<int> CreateGroupMemberAsync(GroupMember Item)
```
## Summary
Create a new group member
## Parameters
* _Item_: Group member you want to create
## Returns
Unique ID of the created group member, or -1 in case of failure
# DeleteGroupMemberAsync
## Syntax
```csharp
Task<bool> DeleteGroupMemberAsync(int ItemID)
```
## Summary
Delete an existing group member
## Parameters
* _ItemID_: Group member's unique ID
## Returns
True in case of success, or false in case of failure
# GetGrantsAsync
## Syntax
```csharp
Task<IEnumerable<Grant>> GetGrantsAsync(int ProfileID)
```
## Summary
Returns a list of profile grants
## Parameters
* _ProfileID_: int
## Returns
An enumeration of profile grants, or null in case of error
# CreateGrantAsync
## Syntax
```csharp
Task<int> CreateGrantAsync(Grant Item)
```
## Summary
Create a new grant
## Parameters
* _Item_: Grant you want to create
## Returns
Unique ID of the created grant, or -1 in case of failure
# DeleteGrantAsync
## Syntax
```csharp
Task<bool> DeleteGrantAsync(int ItemID)
```
## Summary
Delete an existing grant
## Parameters
* _ItemID_: Grant's unique ID
## Returns
True in case of success, or false in case of failure
# UpdateGrantAsync
## Syntax
```csharp
Task<bool> UpdateGrantAsync(Grant Item)
```
## Summary
Update an existing grant
## Parameters
* _Item_: Grant you want to update. GrantID value must be set
## Returns
True in case of success, or false in case of failure
# GetGroupsAsync
## Syntax
```csharp
Task<IEnumerable<Group>> GetGroupsAsync()
```
## Summary
Returns a list of groups
## Parameters
None
## Returns
An enumeration of groups, or null in case of error
# CreateGroupAsync
## Syntax
```csharp
Task<int> CreateGroupAsync(Group Item)
```
## Summary
Create a new group
## Parameters
* _Item_: Group you want to create
## Returns
Unique ID of the created group, or -1 in case of failure
# DeleteGroupAsync
## Syntax
```csharp
Task<bool> DeleteGroupAsync(int ItemID)
```
## Summary
Delete an existing group
## Parameters
* _ItemID_: Group's unique ID
## Returns
True in case of success, or false in case of failure
# UpdateGroupAsync
## Syntax
```csharp
Task<bool> UpdateGroupAsync(Group Item)
```
## Summary
Update an existing group
## Parameters
* _Item_: Group you want to update. GroupID value must be set
## Returns
True in case of success, or false in case of failure
# GetAccountsAsync
## Syntax
```csharp
Task<IEnumerable<Account>> GetAccountsAsync()
```
## Summary
Returns a list of accounts
## Parameters
None
## Returns
An enumeration of accounts, or null in case of error
# CreateAccountAsync
## Syntax
```csharp
Task<int> CreateAccountAsync(Account Item)
```
## Summary
Create a new account
## Parameters
* _Item_: Account you want to create
## Returns
Unique ID of the created account, or -1 in case of failure
# UpdateAccountAsync
## Syntax
```csharp
Task<bool> UpdateAccountAsync(Account Item)
```
## Summary
Update an existing account
## Parameters
* _Item_: Account you want to update. AccountID value must be set
## Returns
True in case of success, or false in case of failure
# GetCurrentAccountAsync
## Syntax
```csharp
Task<Account> GetCurrentAccountAsync()
```
## Summary
Returns current calling account information
## Parameters
None
## Returns
An account, or null in case of error
# GetCurrentProfileAsync
## Syntax
```csharp
Task<Profile> GetCurrentProfileAsync()
```
## Summary
Returns current calling profile information
## Parameters
None
## Returns
A profile, or null in case of error
# GetOptionAsync
## Syntax
```csharp
Task<Option> GetOptionAsync()
```
## Summary
Returns option for the current account
## Parameters
None
## Returns
An option, or null in case of error
# UpdateOptionAsync
## Syntax
```csharp
Task<bool> UpdateOptionAsync(Option Option)
```
## Summary
Update an existing option
## Parameters
* _Option_: Option
## Returns
True in case of success, or false in case of failure
# GetLayersAsync
## Syntax
```csharp
Task<IEnumerable<Layer>> GetLayersAsync()
```
## Summary
Returns a list of layers
## Parameters
None
## Returns
An enumeration of layers, or null in case of error
# CreateLayerAsync
## Syntax
```csharp
Task<int> CreateLayerAsync(Layer Item)
```
## Summary
Create a new layer
## Parameters
* _Item_: Layer you want to create
## Returns
Unique ID of the created layer, or -1 in case of failure
# UpdateLayerAsync
## Syntax
```csharp
Task<bool> UpdateLayerAsync(Layer Item)
```
## Summary
Update an existing layer
## Parameters
* _Item_: Layer you want to update. LayerID value must be set
## Returns
True in case of success, or false in case of failure
# GetEmployeeViewsAsync
## Syntax
```csharp
Task<IEnumerable<EmployeeView>> GetEmployeeViewsAsync()
```
## Summary
Returns a list of employee views for the current account
## Parameters
None
## Returns
An enumeration of employee views, or null in case of error
# CreateEmployeeViewAsync
## Syntax
```csharp
Task<int> CreateEmployeeViewAsync(EmployeeView Item)
```
## Summary
Create a new employee view
## Parameters
* _Item_: Employee view you want to create
## Returns
Unique ID of the created employee view, or -1 in case of failure
# DeleteEmployeeViewAsync
## Syntax
```csharp
Task<bool> DeleteEmployeeViewAsync(int ItemID)
```
## Summary
Delete an existing employee view
## Parameters
* _ItemID_: Employee view's unique ID
## Returns
True in case of success, or false in case of failure
# UpdateEmployeeViewAsync
## Syntax
```csharp
Task<bool> UpdateEmployeeViewAsync(EmployeeView Item)
```
## Summary
Update an existing employee view
## Parameters
* _Item_: Employee view you want to update. EmployeeViewID value must be set
## Returns
True in case of success, or false in case of failure
# GetActivityTypeViewsAsync
## Syntax
```csharp
Task<IEnumerable<ActivityTypeView>> GetActivityTypeViewsAsync()
```
## Summary
Returns a list of activity type views for the current account
## Parameters
None
## Returns
An enumeration of activity type views, or null in case of error
# CreateActivityTypeViewAsync
## Syntax
```csharp
Task<int> CreateActivityTypeViewAsync(ActivityTypeView Item)
```
## Summary
Create a new activity type view
## Parameters
* _Item_: Activity type view you want to create
## Returns
Unique ID of the created activity type view, or -1 in case of failure
# DeleteActivityTypeViewAsync
## Syntax
```csharp
Task<bool> DeleteActivityTypeViewAsync(int ItemID)
```
## Summary
Delete an existing activity type
## Parameters
* _ItemID_: Activity type's unique ID
## Returns
True in case of success, or false in case of failure
# UpdateActivityTypeViewAsync
## Syntax
```csharp
Task<bool> UpdateActivityTypeViewAsync(ActivityTypeView Item)
```
## Summary
Update an existing activity type view
## Parameters
* _Item_: Activity type view you want to update. ActivityTypeViewID value must be set
## Returns
True in case of success, or false in case of failure
# GetEmployeeViewMembersAsync
## Syntax
```csharp
Task<IEnumerable<EmployeeViewMember>> GetEmployeeViewMembersAsync(int ViewID)
```
## Summary
Returns a list of employee view members
## Parameters
* _ViewID_: Unique ID of the view
## Returns
An enumeration of employee view members, or null in case of error
# CreateEmployeeViewMemberAsync
## Syntax
```csharp
Task<int> CreateEmployeeViewMemberAsync(EmployeeViewMember Item)
```
## Summary
Create a new employee view member
## Parameters
* _Item_: Employee view member you want to create
## Returns
Unique ID of the created employee view member, or -1 in case of failure
# DeleteEmployeeViewMemberAsync
## Syntax
```csharp
Task<bool> DeleteEmployeeViewMemberAsync(int ItemID)
```
## Summary
Delete an existing employee view
## Parameters
* _ItemID_: Employee view's unique ID
## Returns
True in case of success, or false in case of failure
# GetActivityTypeViewMembersAsync
## Syntax
```csharp
Task<IEnumerable<ActivityTypeViewMember>> GetActivityTypeViewMembersAsync(int ViewID)
```
## Summary
Returns a list of activity type view members
## Parameters
* _ViewID_: Unique ID of the view
## Returns
An enumeration of activity type view members, or null in case of error
# CreateActivityTypeViewMemberAsync
## Syntax
```csharp
Task<int> CreateActivityTypeViewMemberAsync(ActivityTypeViewMember Item)
```
## Summary
Create a new activity type view member
## Parameters
* _Item_: Activity type view member you want to create
## Returns
Unique ID of the created activity type view member, or -1 in case of failure
# DeleteActivityTypeViewMemberAsync
## Syntax
```csharp
Task<bool> DeleteActivityTypeViewMemberAsync(int ItemID)
```
## Summary
Delete an existing activity type view
## Parameters
* _ItemID_: Activity type view's unique ID
## Returns
True in case of success, or false in case of failure
# HasWriteAccessToEmployeeAsync
## Syntax
```csharp
Task<bool> HasWriteAccessToEmployeeAsync(int EmployeeID)
```
## Summary
Indicates if current account has write access to the given employee
## Parameters
* _EmployeeID_: Unique ID of the employee
## Returns
True if current account has write access, False otherwise
# HasWriteAccessToActivityAsync
## Syntax
```csharp
Task<bool> HasWriteAccessToActivityAsync(int ActivityID)
```
## Summary
Indicates if current account has write access to the given activity type
## Parameters
* _ActivityID_: int
## Returns
True if current account has write access, False otherwise
