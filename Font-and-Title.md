## Application Font

In this section you can set the font for your application. Specify the URL of the font here.

```php
"font" => "https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap"
```

Hence, to apply the font globally, set the `$global-font-family` variable in the `_variables.scss` file.

```scss
$global-font-family: "Inter", sans-serif;
```

> Note: Don't forget to import the `_variables.scss` file to your main `app.scss`.

<hr>

## Application Title

The second section of the config file is about the application title. There are three keys:

1. `title`: The default title of your application. In absence of title section in any page, this will be shown instead. (optional)
2. `title_prefix`: If you want to append something before your usual application title, define here. (optional)
3. `title_suffix`: Like `title_prefix`, you can append something after the usual application title. (optional)

> Note: The `title_prefix` and `title_suffix` keys accept html tags and entities.
