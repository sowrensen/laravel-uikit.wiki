To render sidebar items properly and to detect the active link so that necessary classes can be applied on them, each sidebar menu item goes throw a set of filters. By default, these are the default filters that are mandatory for the sidebar to work correctly:

```php
'filters' => [
    \Sowren\LaravelUikit\Menu\Filters\HrefFilter::class,
    \Sowren\LaravelUikit\Menu\Filters\ActiveFilter::class,
    \Sowren\LaravelUikit\Menu\Filters\ClassFilter::class,
]
```

By  implementing a custom filter, you can manipulate sidebar link attributes as you want. Writing a custom filter is easy, implement the `Sowren\LaravelUikit\Menu\Filters\FilterInterface` interface and define the `transform()` method.

```php

use \Sowren\LaravelUikit\Menu\Filters\FilterInterface;

class CustomFilter implements FilterInterface
{
    /**
     * Transform a sidebar menu item.
     *
     * @param  array  $item
     * @return array
     */
    public function transform(array $item)
    {
        // do something

        return $item;
    }
}
```

Here you can determine the visibility of an item for a particular role of user by manipulating the [`restricted`](https://github.com/sowrensen/laravel-uikit/wiki/Sidebar#restricted) attribute of sidebar link.
