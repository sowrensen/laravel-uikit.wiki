## Integration

**Laravel UIKit** provides UIKit styled pagination views which can be integrated with the Paginator of Laravel. To enable these, add the following lines to the `boot()` method of your `AppServiceProvider` class.

```php
// app/Providers/AppServiceProviders.php

use Illuminate\Pagination\Paginator;

...

public function boot()
{
    Paginator::defaultView('uikit::paginations.default');
    Paginator::defaultSimpleView('uikit::paginations.simple');
}
```

## Setting the alignment

**Laravel UIKit** provides a convenient way to change the alignment of the pagination. There are two ways:

### Globally

Set the CSS class name using the following key in `uikit.php` config file,

```php
'pagination_align' => 'uk-flex-center'
```

### Locally, during runtime

Pass the CSS class name using `$align` key within the `links()` method:

```blade
<div class="uk-card-footer">
    {{ $users->appends(request()->query())->links('', ['align' => 'uk-flex-center']) }}
</div>
```

> Note: Locally defined class will always override the global class. Also, if you want to use the default alignment—which is left—leave the config key empty.