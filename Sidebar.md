The `sidebar` group is for customizing the sidebar and defining the sidebar menus.

## Theme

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

## Menu

This is the section where you would define the sidebar navigation links. An item can be one of these three: i) **header**, ii) **divider**, or iii) **link**. A link can have a submenu, where a submenu may consists of these three subsequently.

### Header

A header element should be defined with the array key `header` and the value represents the header text.

```php
['header' => 'General']
```

### Divider

Like header, a divider can be defined with the key `divider`. The value of this key can be set to `true` or `false` in order to toggle the divider visibility.

```php
['divider' => true]
```

### Link

Links are the actual navigation items in sidebar. You can combine generic items by grouping them in submenu under a menu. However, the attributes are same both for the menu and the submenus.

> Note: To be able to qualify as a link, an item must have to have a `text`, and a `route` or a `url` attribute.

**The attributes at a glance**

<table>
    <tr>
        <td>text</td>
        <td>route</td>
        <td>url</td>
        <td>icon</td>
        <td>attributes</td>
    </tr>
    <tr>
        <td>id</td>
        <td>submenu</td>
        <td>label</td>
        <td>label_type</td>
        <td>active</td>
    </tr>
    <tr>
        <td>restricted</td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
</table>

#### text

Text is what will be shown between the `<a>` and the `</a>` tag, i.e., the name of the link. (required)

```php
'text' => 'Profile'
```

#### route

The standard Laravel route name. Note that any non-existing route will throw an error. (required unless `url` is defined)

```php
'route' => 'profile'
```

#### url

Instead of route name, you can specify the plain URL for a link. (required unless `route` is defined)

```php
'url' => '/profile'
```

> Note: Avoid using `route` and `url` together.

#### icon

UIKit icon name to show beside the text. (optional)

```php
'icon' => 'user'
```

#### attributes

If you want to specify any UIKit attribute, you can define here. For example if any of your link should be treated as `uk-toggle`, you can specify the attribute here. Using this key, you can trigger a modal. (optional)

```php
'attributes' => 'uk-toggle'
```

#### id

Set an ID to a link. (optional)

```php
'id' => 'switch'
```

#### submenu

Here you can define multilevel menu and group generic links together. It takes an array of items, which can be a header, a divider, or a link. (optional)

```php
[
    'text' => 'Accounts',
    'icon' => 'gitter',
    'submenu' => [
        [
            'text' => 'Profile',
            'submenu' => [
                [...],
                [...]
            ]
        ],
        [
            'text' => 'Change avatar',
            'url' => '/avatar/change'
        ]
    ]
]
```

> Note: Usually the parent item should not have a route, a url, or an attributes key defined. Even if they are, they will not render.


#### label

If you want to show a `uk-label` beside a link, you can specify the text of the label here. (optional)

```php
[
    'text' => 'Messages',
    'url' => '/messages',
    'icon' => 'mail',
    'label' => '15'
]
```

#### label_type

Set the color of the label. Specify any standard UIKit label class.

```php
[
    'text' => 'Messages',
    'url' => '/messages',
    'icon' => 'mail',
    'label' => '15',
    'label_type' => 'success'
]
```

> Note: Doesn't work when `uk-light` class is set to the parent element.

#### active

Laravel-UIKit package can detect the current active link and set necessary classes automatically to the corresponding item and the parent item (in case of nested items). But you can specify a custom pattern to follow or can explicitly mark a link as active. (optional)

The `active` key may accept three type of value, boolean (true or false), string (regex pattern or string pattern), or an array (set of regex pattern or string pattern).

```php
'active' => true
```

or,

```php
'active' => 'users/*/profile' // maches any users/{user}/profile url
```

or,

```php
'active' => ['users/*/profile', 'regex:/users\/\d+\/profile/'] // maches any users/{user}/profile url
```


#### restricted

This is a boolean key, by setting `true` or `false`, you can control visibility of an item.

```php
'restricted' => true
```

However it is pretty lame to hard-code the visibility. To determine the visibility dynamically you can define your own filter. You will see how to define custom filters in the next section.
