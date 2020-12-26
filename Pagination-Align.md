### Integration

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