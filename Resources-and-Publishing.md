## Config file

The package comes with a config file and some basic Laravel Blade views. While you can use the built-in layout without any modification, you have to publish the config file in order to configure your application related settings and the sidebar menus. To do so, run:

```shell
php artisan vendor:publish --tag=uikit-config
```

A PHP file named `uikit.php` will be copied to the **config** directory of your application. You will find description of each config key in **Configuration** section.

## Blade views

If you do want to customize the built-in views, just publish them by running:

```shell
php artisan vendor:publish --tag=uikit-views
```

You are going to find them in **resources/views/vendor/uikit** directory of your application. See the [Usage](https://github.com/sowrensen/laravel-uikit/wiki/Usage) page for creating and customizing layouts.