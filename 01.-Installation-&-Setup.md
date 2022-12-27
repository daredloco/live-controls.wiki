# Installation
Composer:
```ps
composer require helvetiapps/live-controls
```

# Setup
1. Run migrations, this will add all necessary tables
2. Add HasGroups and HasPermissions traits to your user class
```php
use Helvetiapps\LiveControls\Traits\UserGroups\HasGroups;
use Helvetiapps\LiveControls\Traits\UserPermissions\HasPermissions;
```

# Configuration
1. To edit the configurations first copy the livecontrols.php configuration files to your config folder with:
```
php artisan vendor:publish --tag=livecontrols-config
```

### Content of the Configuration File
Here is a list of all variables inside the configuration file

#### routes_users
Type: Array
Description: Those routes are used by the Admin Interface to be able to add, edit and remove Users.
Example:
```php
routes_users => ['create' => 'createUser', 'edit' => 'editUser', 'delete' => 'deleteUser']
```

#### admininterface_enabled
Type: boolean
Description: If set to true, the Admin Interface will be enabled
Example:
```php
admininterface_enabled => true
```

#### admininterface_master
Type: integer
Description: Sets the masteraccount, this account has access to everything, independent of the permissions or if he is inside one of the admin groups.
Example:
```php
admininterface_master => 1 //The user with the ID 1 will be master
```

#### admininterface_prefix
Type: string
Description: This prefix will be used inside the Route Group for all admin interface routes. it will be "yourwebsite.com/admininterface_prefix/dashboard" etc.
Example:
```php
admininterface_prefix => 'admin'
```

#### admininterface_customcontrols
Type: array
Description: You can add custom livewire controls to the Admin Interface by adding their names to the array.
Example:
```php
admininterface_customcontrols => ['statistics']
```

#### usergroups_enabled
Type: boolean
Description: If set to true, the User Groups will be enabled.
Example:
```php
usergroups_enabled => true
```

#### usergroups_admins
Type: array
Description: Sets the groups that will be admins, they will have access to the Admin Interface and every route with the 'admin' Middleware
Example:
```php
usergroups_admins => ['admin']
```

#### userpermissions_enabled
Type: boolean
Description: If set to true, the User Permissions will be enabled.
Example:
```php
userpermissions_enabled => true
```

#### payments_enabled
Type: boolean
Description: If set to true, the Payments System will be enabled.
Example:
```php
payments_enabled => true
```

#### payments_backends
Type: array
Description: An array of payment backends you want to enable in your system. Avaiable systems are 'iugu' and 'pagseguro'
Example:
```php
payments_backends => ['pagseguro']
```