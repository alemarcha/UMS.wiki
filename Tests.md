# Tests

List of test currently working.

## API

    (0.0), GET /
    (0.1), GET /api/ping response.

## User

    (1.0), POST User Register created OK.
    (1.1), POST User Register duplicated.
    (1.2), POST User Register created to Update OK.
    (1.3), POST User Register error email empty.
    (1.4), POST User Register error firstName empty.
    (1.5), POST User Register error lastname empty.
    (1.6), POST User Register error password empty.
    (1.7), PUT Update incorrect user /api/users/
    (1.8), PUT Update correct user /api/users/
    (1.9), Disable user.
    (1.10), Log-in user in the system /api/users/login.
    (1.11), Try to access with incorrect password.
    (1.12), Try to access with incorrect email.
    (1.13), PUT Update user with two roles

## Roles

    (2.0), Create a new role.
    (2.0.1), Try to create a new role with missing field roleName.
    (2.1), Update role /api/roles/:role/update.
    (2.2), Disable role.
    (2.3), Create another role.
    (2.4), Update a role with a name already in use.

## Permissions

    (3.0), Create a new permission.
    (3.0.1), Try to create a new permission with missing field permissionName.
    (3.1), Update a permission.
    (3.2), Disable permission.
    (3.3), Create another permission.
    (3.4), Update a permission with a name already in use.
