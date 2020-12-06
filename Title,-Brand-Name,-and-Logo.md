### Application Title

The first section of the config file is about the application title. There are three keys:

1. `title`: The default title of your application. In absence of title section in any page, this will be shown instead. (optional)
2. `title_prefix`: If you want to append something before your usual application title, define here. (optional)
3. `title_suffix`: Like `title_prefix`, you can append something after the usual application title. (optional)

> Note: The `title_prefix` and `title_suffix` keys accept html tags and entities.

<hr>

### Brand Name and Logo

In this section, you can set the brand name and logo for your application. These which will be shown on auth pages and in the top navigation bar. There are three keys:

1. `brand_name`: Name of your application. (required)
2. `brand_logo`: Logo for your application. Specify the path, e.g., `/images/logo.svg`. (optional)
3. `brand_logo_alt_text`: The alternate text for brand logo. (optional)

<hr>

### Application Favicon

In this section, you can enable/disable the favicon of your app.

- `favicon`: Specify the relative path. e.g., `images/favicon.png`. If you set it to null, favicon won't be loaded. (optional)
