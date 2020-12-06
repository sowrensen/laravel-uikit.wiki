The `sidebar` group is for customizing the sidebar and defining the sidebar menus.

#### Theme

Here you can set the theme of your sidebar.

```php
theme => "dark" // or, "light"
```

However, **this only works for desktop view**. To change the theme in mobile view, which is by default dark, you have to **customize UIKit variables**. Set these following variables in `_variables.scss`  and import it to your main scss file.

```scss
// _variables.scss

$offcanvas-bar-background: #F7F7F7;
$offcanvas-bar-color-mode: dark;
```

#### Menu

This is the section where you would define the sidebar navigation links. An item can be one of these three: i) **header**, ii) **divider**, or iii) **link**. A link can have a submenu, where a submenu may consists of these three subsequently.

##### Header

A header element should be defined with the array key `header` and the value represents the header text.

```php
['header' => 'General']
```

##### Divider

Like header, a divider can be defined with the key `divider`. The value of this key can be set to `true` or `false` in order to toggle the divider visibility.

```php
['divider' => true]
```

##### Link
