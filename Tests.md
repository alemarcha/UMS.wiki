List of test currently working.

## API Off-topic

    (0.0), GET /
    (0.1), GET /api/ping response.
    (0.1.1), GET /api/asfsz Handle 404 error test

## User Valid JWT and refresh
    (1.0.0), GET /api/users/validJWT with jwt expired
    (1.0.1), GET /api/users/validJWT with jwt hashed with different secret key
    (1.0.2), 200, GET /api/users/validJWT Check if JWT save after login is valid
    (1.0.3), 401, GET /api/users/refreshJWT Check if Try to refresh invalid token
    (1.0.4), 401, GET /api/users/refreshJWT Try to refresh an expired token
    (1.0.5), 200, GET /api/users/refreshJWT Try to refresh a valid token

## User register
    (1.1.0), POST /api/users/register Register a new user
    (1.1.1), POST /api/users/register User Register created to Update.
    (1.1.2), POST /api/users/register Register a new user
    (1.1.3), POST /api/users/register User Register that is duplicated
    (1.1.4), POST /api/users/register User Register error with a empty email
    (1.1.5), POST /api/users/register User Register error with a empty firstName.
    (1.1.6), POST /api/users/register User Register error with a empty lastname.
    (1.1.7), POST /api/users/register User Register error with a empty password.
    (1.1.8), 201, POST /api/users/register Register a new user with and array of roles
    (1.1.9), 400, POST /api/users/register Try to register a new user with an invalid array of roles.

## User Update
    (1.2.0), 409, PUT /api/users/:email/update User updated user duplicate email
    (1.2.1), 200, PUT /api/users/:email/update Update correct user
    (1.2.2), 200, PUT /api/users/:email/update  Update user with an array of roles
    (1.2.3), 400, PUT /api/users/:email/update Try to update user with an array of roles that are disabled
    (1.2.4), 400, PUT /api/users/:email/update  Try to update a user with a role that does not exist
## User Update Password
    (1.3.0), PUT /api/users/:email/updatePassword Update password with no correct current password
    (1.3.1), PUT /api/users/:email/updatePassword Update password with empty current password 
    (1.3.2), PUT /api/users/:email/updatePassword Update password with empty new password
    (1.3.3), PUT /api/users/:email/updatePassword Update password with not equals new password 
    (1.3.4), PUT /api/users/:email/updatePassword Update password correct user 
    (1.3.5), PUT /api/users/:email/updatePassword Update password with no correct current password
## User login
    (1.4.0), 200, POST /api/users/login Log-in user in the system with new Password
    (1.4.1), 401, POST /api/users/login Log-in user in the system with old Password
    (1.4.2), 200, POST /api/users/login Log-in user in the system
    (1.4.3), 401, POST /api/users/login Try to access with incorrect password
    (1.4.4), 401, POST /api/users/login Try to access with incorrect email
## User delete
    (1.5.0), 200, GET /api/users/search Disable user

## User search
    (1.6.0), 200, /api/users/search Search  1 user by email which is not active
    (1.6.1), 200, /api/users/search Search 1 active users by exacly match email which is not active
    (1.6.2), 200, /api/users/search Search active users by email which does not exists
    (1.6.3), 200, /api/users/search Search 2 active users  by name
    (1.6.4), 200, /api/users/search Search active users by name  which do not exist
    (1.6.5), 200, /api/users/search Search active users by lastname
    (1.6.6), 200, /api/users/search Search active users by lastname  which do not exist 
    (1.6.7), 200, /api/users/search Search 2 active users by roles
    (1.6.8), 200, /api/users/search Search 1active users by roles

## Role create
    (2.0.0), 201, POST /api/roles/create Create a new role
    (2.0.1), 201, POST /api/roles/create Create another role
    (2.0.2), 201, POST /api/roles/create Create another role in order to use an array of roles
    (2.0.3), 400, POST /api/roles/create Try to create a new role with missing field roleName
    (2.0.4), 409, POST /api/roles/create Try to create a role with a name already in use.
    (2.0.5), 201, POST /api/roles/create Create another role with an array of permissions
    (2.0.6), 400, POST /api/roles/create Try to create a role with invalid permission array

## Role update
    (2.1.0), 200, PUT /api/roles/:role/update Update role
    (2.1.1), 409, PUT /api/roles/:role/update Try to update a role with a name already in use
    (2.1.2), 200, PUT /api/roles/:role/update Update a role with an array of permissions
    (2.1.3), 400, PUT /api/roles/:role/update Try to update a role with a permission that does not exist
    (2.1.4), 400, PUT /api/roles/:role/update Update a role with an array of permissions with a permission disabled


## Role delete
    (2.2.0), 200, DELETE /api/roles/:role/delete Disable role

## Role search
    (2.3.0), 200, GET /api/roles/search Search 2 roles by name which are active
    (2.3.1), 200, GET /api/roles/search Search  1 role by name which is not active
    (2.3.2), 200, GET /api/roles/search Search roles by name which does not exist
    (2.3.3), 200, GET /api/roles/search Search active roles by permissions
    (2.3.4), 200, GET /api/roles/search Search active roles by permissions

## Permission create
    (3.0.0), 201, POST /api/permissions/create Create a new permission
    (3.0.1), 201, POST /api/permissions/create Create another permission
    (3.0.2), 201, POST /api/permissions/create Create another permission in order to use an array of permissions
    (3.0.3), 409, POST /api/permissions/create Try to create a permission with a name already in use.
    (3.0.4), 400, POST /api/permissions/create Try to create a new permission with missing field permissionName.

## Permission update
    (3.1.0), 200, PUT /api/permissions/:permission/update Update a permission
    (3.1.1), 409, PUT /api/permissions/:permission/update Update a permission with a name already in use

## Permission delete
    (3.2.0), 200, DELETE /api/permissions/:permission/delete Disable permission

## Permission search
    (3.3.0), 200, GET /api/permissions/search Search 1 permissions by name which is active
    (3.3.1), 200, GET /api/permissions/search Search 1 permissions by name which is not active
    (3.3.2), 200, GET /api/permissions/search Search permissions by name which does not exist

