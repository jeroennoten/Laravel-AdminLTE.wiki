In this section we introduce some special menu items available for the **sidebar** and/or the **top navbar**. They are treated on a separate section because requires special or uncommon configuration.

## Navbar Search

It's possible to add a search input in the **top navbar** using a menu item with the following configuration of attributes:

```php
[
    'type'         => 'navbar-search',
    'text'         => 'search',        // Placeholder for the underlying input.
    'topnav_right' => true,            // Or "topnav => true" to place on the left.
    'url'          => 'navbar/search', // The url used to submit the data ('#' by default).
    'method'       => 'post',          // 'get' or 'post' ('get' by default).
    'input_name'   => 'searchVal',     // Name for the underlying input ('adminlteSearch' by default).
    'id'           => 'navbarSearch'   // ID attribute for the underlying input (optional).
]
```

> **Important:** For package versions under `v3.6.0` you need to use the legacy configuration replacing `type => 'navbar-search'` by `search => true`. However, you should note that legacy support will be discarded on the future.

### Server Side Processing

For the previous definition, you may define a route and a controller to catch the submitted keywords, as shown below:

```php
Route::match(
    ['get', 'post'],
    '/navbar/search',
    'SearchController@showNavbarSearchResults'
);
```
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;

class SearchController extends Controller
{
    ...

    /**
     * Show the navbar search results.
     *
     * @param Request $request
     * @return View
     */
    public function showNavbarSearchResults(Request $request)
    {
        // Check that the search keyword is present.

        if (! $request->filled('searchVal')) {
            return back();
        }

        // Get the search keyword.

        $keyword = $request->input('searchVal');

        Log::info("A navbar search was triggered with next keyword => {$keyword}");

        // TODO: Create the search logic and return adequate response (maybe a view
        // with the results).
        // ...
    }

    ...
}
```

## Sidebar Search

It's possible to place a custom search input in your **sidebar** menu using an item with the following configuration of attributes:

```php
[
    'type'       => 'sidebar-custom-search',
    'text'       => 'search',         // Placeholder for the underlying input.
    'url'        => 'sidebar/search', // The url used to submit the data ('#' by default).
    'method'     => 'post',           // 'get' or 'post' ('get' by default).
    'input_name' => 'searchVal',      // Name for the underlying input ('adminlteSearch' by default).
    'id'         => 'sidebarSearch'   // ID attribute for the underlying input (optional).
]
```

> **Important:** For package versions under `v3.6.0` you need to use the legacy configuration replacing `type => 'sidebar-custom-search'` by `search => true`. However, you should note that legacy support will be discarded on the future.

For the previous definition, you may define a route and a controller to catch the submitted keywords as explained on the previous [navbar search](#navbar-search) example.

## Sidebar Search Over Menu Items

> **Important:** Available only for package versions `>= v3.6.0`.

It's also possible to place a search input in your **sidebar** menu that will automatically search over the available menu items using the following configuration of attributes:

```php
[
    'type' => 'sidebar-menu-search',
    'text' => 'search',           // Placeholder for the underlying input.
    'id'   => 'sidebarMenuSearch' // ID attribute for the underlying input (optional).
]
```

Note the purpose of this item is to search over the set of available menu items in your sidebar and display the results automatically. It will not submit anything, so you don't need a route/controller definition for this item. Check the next image for an overview:

![Sidebar-Menu-Search](https://user-images.githubusercontent.com/63609705/115459131-11102280-a1fd-11eb-87fc-1760a1c101ea.png)

## Navbar Fullscreen Widget

> **Important:** Available only for package versions `>= v3.6.0`.

It's possible to place a full screen widget button in your **top navbar** using the following configuration of attributes:

```php
[
    'type'         => 'fullscreen-widget',
    'topnav_right' => true, // Or "topnav => true" to place on the left.
]
```

You should note the widget is automatically handled by the underlying **AdminLTE** template and there is no extra configuration for it.