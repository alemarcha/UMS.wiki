List of test currently working.

## API

    (0.0), GET /
    (0.1), GET /api/ping response.

## User

    (1.0), Register a new user.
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
