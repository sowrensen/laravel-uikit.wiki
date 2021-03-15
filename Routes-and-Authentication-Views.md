## Routes

In this section you can specify the authentication route names. By default, the route names of Laravel 8 are provided. If you are using custom routes or earlier versions, configure them accordingly. These route names will be used in the authentication pages.

```php
'routes' => [
        'login_route' => 'login',
        'logout_route' => 'logout',
        'profile_route' => 'profile',
        'register_route' => 'register',
        'password_reset' => 'password.request',
        'password_email' => 'password.email',
        'password_update' => 'password.update',
        'password_confirm' => 'password.confirm',
        'verification_send' => 'verification.send'
    ],
```

> Note: Only route names are allowed here, not URLs. And route name used in auth views are configurable here only. Laravel may have some additional routes depending on your auth scaffolding (e.g., laravel-ui, laravel-breeze, or fortify.

> Note: Routes are being checked using `\Route::has()` method, hence in case of an invalid route name, '#' will be set as action. If your defined routes are not working, this might be the case.

<hr>

## Authentication View

In this group, you can customize the look of default authentication views. Note that, for simplicity, only **login**, **register**, and **forgot password** views are provided. You can follow the structure of these pages to create other authentication views like **email confirmation** and **password reset**. There are three keys to customize the base layout:

1. `heading_classes`: Heading is the section where your brand name and logo will be displayed. (optional)
2. `heading_image_classes`: Classes to apply on the brand logo in heading section. (optional)
3. `card_classes`: Classes to apply on the base card component. (optional)

The classes applied by default are generic UIKit classes.
