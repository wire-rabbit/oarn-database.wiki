## Managing Users

### Creating a New User

In the toolbar, click _Options_ and select _Manage Users_. There are two sections in the window that appears. Along the top you will see _Create New User_ and, at the bottom, _Manage Existing Users_. These are drawers that open and close when you click the triangles at the right. 

The _Create New User_ view will be open when the window first appears:

![Create New User](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/create-new-user.png)

Each field is required:
* Username: must be 30 characters or less in length, using only letters, numbers, or these special characters: - _ @ . +

* Password: must be 8-30 characters long with a mix of upper and lowercase letters, numbers, and symbols, and it cannot contain the username.

* Role: this value isn't used anywhere else in the system at present, but may be in the future. 

* Privileges: this will determine whether the new user has read-only, read-write, or admin rights to the current agency.

* User Must Change Password: if checked, the user will be required to change his/her password at their next logon. This is highly recommended.

* User Is Active: if unchecked, the user account will still be created but not able to log in.

* Add User to Staff Dropdowns: if checked, the new user's name will be added to the dropdown lists for things like case managers and home visits.

Click _Create User Account_ to create the account, or click _Close_ to cancel the operation.

**Note:** You will need to close and re-open the control before the new account will appear in the _Managing Existing Users_ section.

### Managing Existing Users

In the toolbar, click _Options_ and select _Manage Users_. In the window that appears, near the bottom, click the triangle next to _Manage Existing Users_. This will expand that section, showing you these controls:

![Modify Users](https://github.com/wire-rabbit/oarn-database/blob/master/wiki-images/modify-user.png)

All of the user accounts you have modify-rights to will appear in the _Select User to Modify_ dropdown list. When you select a user, their details will appear in the control fields.

Each of these fields follows the same rules as when creating a new user (see above).

If you do not want to change the user's password, leave _Password_ and _Confirm Password_ blank. Their password will only be changed if these two fields are completed. Remember that best practice is to require that the user change his or her password on their next logon.

You can immediately disable an account by unchecking _User Is Active_.

To confirm your changes, click _Modify User Account_.

**Note:** You may have noticed that the _Role_ field does not appear in the _Modify Existing Users_ section. Not all user accounts belong to staff and many staff in the dropdown lists do not have user accounts. This means that there is no direct link between a user account and their name in dropdown lists of staff. It is possible to add their name to these lists when the account is created, but the dropdown itself needs to be modified to change their details. That will be available in a future version of the database, but for now any changes to the staff dropdown lists should be sent to the database administrator.