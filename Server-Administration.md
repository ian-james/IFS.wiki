# Server Administration
IFS has limited web-facing administrative functionality. This is intentional. Most administrative tasks can and should be performed by executing scripts server-side.

## Types of Users
Currently IFS has three types of user roles:
 1. Administrator
 2. Developer
 3. Student

These are represented in the RDBMS as the following:

`user_roles`

| roleId | type      |
|--------|-----------|
| 1      | admin     |
| 2      | developer |
| 3      | student   |

Accounts created using the web interface are given student roles by default, and must be assigned different `roleId`s manually.

A user can be given admin permissions by `INSERT INTO user_role (userId, roleId) VALUES ($UID, 1);`

Running the installation script should create a new user with `userId: 1` and `roleId: 1`. This means that the first user for an installation is automatically registered as an administrator by default.

## Scripts
It is planned that several scripts will be available to perform some common administrative tasks, such as changing users' `roleId`, adding new administrative accounts, and deleting user accounts.