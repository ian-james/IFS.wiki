# Server Administration
IFS has limited web-facing administrative functionality. This is intentional. Most administrative tasks can and should be performed by executing scripts server-side.

## Types of Users
Currently IFS has three types of user roles.
These are represented in the RDBMS as the following:

`user_roles`

| roleId | type      |
|--------|-----------|
| 1      | admin     |
| 2      | developer |
| 3      | student   |

Accounts created using the web interface are given student roles by default, and must be assigned different `roleId`s manually.

A user can be given admin permissions by `INSERT INTO user_role (userId, roleId) VALUES ($UID, 1);`

If you have run the installation script, then these roles should be set up in the database correctly. Register a new user from the web interface immediately after installation completes, and promote this user (userId: 1) to an admin role so that you can easily set up classes, events, assignments, and skills.

## Scripts
It is planned that several scripts will be available to perform some common administrative tasks, such as changing users' `roleId`, adding new administrative accounts, and deleting user accounts.