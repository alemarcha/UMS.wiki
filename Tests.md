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
    (1.5.0), 200, Disable user
## Role create
    (2.0.0), 201, POST /api/roles/create Create a new role
    (2.0.1), 201, POST /api/roles/create Create another role
    (2.0.2), 201, POST /api/roles/create Create another role in order to use an array of roles
    (2.0.3), 400, POST /api/roles/create Try to create a new role with missing field roleName
    (2.0.4), 409, POST /api/roles/create Try to create a role with a name already in use.

## Role update
    (2.1.0), 200, PUT /api/roles/:role/update Update role
    (2.1.1), 409, PUT /api/roles/:role/update Try to update a role with a name already in use
    (2.1.0), 200, PUT /api/roles/:role/update Update role
    (2.1.0), 200, PUT /api/roles/:role/update Update role

## Role delete
    (2.2.0), 200, DELETE /api/roles/:role/delete Disable role

## Permission create
    (3.0.0), 201, POST /api/permissions/create Create a new permission
    (3.0.1), 201, POST /api/permissions/create Create another permission
    (3.0.2), 201, POST /api/permissions/create Create another permission in order to use an array of permissions
    (3.0.3), 409, POST /api/permissions/create Try to create a permission with a name already in use.
    (3.0.4), 400, POST /api/permissions/create Try to create a new permission with missing field permissionName.


    (1.1), User Register that is duplicated
    (1.2), User Register created to Update.
    (1.3), User Register error with a empty email.
    (1.4), User Register error with a empty firstName.
    (1.5), User Register error with a empty lastname.
    (1.6), User Register error with a empty password.
    (1.7), Update a incorrect user.
    (1.8), Update a correct user successfully.
    (1.9), Disable user.
    (1.10), Log-in user in the system.
    (1.11), Try to access with incorrect password.
    (1.12), Try to access with incorrect email.

## Roles

    (2.0), Create a new role.
    (2.0.1), Try to create a new role with missing field roleName.
    (2.1), Update role /api/roles/:role/update.
    (2.2), Disable role.
    (2.3), Create another role.
    (2.4), Try to update a role with a name already in use.
    (2.4.1), Try to create a role with a name already in use.
    (2.5.0), Create another role in order to use an array of roles.
    (2.5.1), Update user with an array of roles.
    (2.5.2), Try to update user with an array of roles that are disabled
    (2.5.3), Try to update a user with a role element that does not exist.

## Permissions

    (3.0), Create a new permission.
    (3.0.1), Try to create a new permission with missing field permissionName.
    (3.1), Update a permission.
    (3.2), Disable permission.
    (3.3), Create another permission.
    (3.3.1), Try to create a permission with a name already in use.
    (3.4), Update a permission with a name already in use.
    (3.5.0), Create another permission in order to use an array of permissions.
    (3.5.1), Update a role with an array of permissions.
    (3.5.2), Try to update a role with a permission element that does not exist.
    (3.5.3), Update a role with an array of permissions with a permission disabled.

    (4.0), Register a new user with an array of roles.
    (4.1), Try to register a new user with an invalid array of roles.
    (4.2), Create another role with an array of permissions.
    (4.3), Try to create a role with invalid permission array.
