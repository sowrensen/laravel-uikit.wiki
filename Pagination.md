## Integration

In this `pagination` group, you can effortlessly toggle the pagination views comes with **Laravel UIKit**. By default these views get registered automatically when you install the package. If you wish to use custom styling, just set the following key to false:

```php
'enabled' => false
```

## Setting the alignment

**Laravel UIKit** provides a convenient way to change the alignment of the pagination. There are two ways:

### Globally

Set the CSS class name using the following key in `uikit.php` config file,

```php
'align' => 'uk-flex-center'
```

### Locally, during runtime

Pass the CSS class name using `$align` key within the `links()` method:

```blade
<div class="uk-card-footer">
    {{ $users->appends(request()->query())->links('', ['align' => 'uk-flex-center']) }}
</div>
```

> Note: Locally defined class will always override the global class. Also, if you want to use the default alignment—which is left—leave the config key empty.
