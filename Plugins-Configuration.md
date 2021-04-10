## Plugins

The `plugins` configuration lets you configure which additional plugins should be included on your blade views. Every plugin is represented with an array that can have the next attributes:

- `active`: Boolean to enable/disable the plugin injection on every blade file. When configured to `false` you will need to include the plugin manually on your blade file using the directive `@section('plugins.PluginName', true)`.
- `files`: An array specifying the plugin files to be included. Each file should be described with another array that can have next properties:

  - `type`: The type of the file, values can be `'css'` or `'js'` strings.
  - `location`: String with the path or uri of the file.
  - `asset`: Boolean to indicate if the location should be output using the Laravel's [asset()](https://laravel.com/docs/helpers#method-asset) function.

The plugin **active** status and the **files** array (even empty) are required attributes for a plugin. The **files**, when added, need to have a **type** attribute (`'js'` or `'css'` string), an **asset** attribute (`true` or `false`) and also a **location** (`string`) specifying the path or uri of the file. When the **asset** attribute is set to `true`, the **location** will be output using the Laravel's `asset()` function.

> **Note:** for package versions greater than `v3.5.0`, the **asset** attribute is optional. There is no need to define it when you expect to setup it to the `false` value.

By default the [DataTables](https://datatables.net/), [Select2](https://select2.github.io/), [ChartJS](https://www.chartjs.org/), [Pace](http://github.hubspot.com/pace/docs/welcome/) and [SweetAlert2](https://sweetalert2.github.io/) plugins are configured out-of-the-box with `CDN` files but they are not active. You can activate them changing the `active` attribute to load it on every page, or instead add a `@section(...)` directive in some specific blade files to automatically inject their files. For example, to inject the **Datatables** plugin you can use the following code at the begin of your blade template:

```blade
@section('plugins.Datatables', true)
```

As an example, the current **Datatables** configuration for the package is:

```php
'plugins' => [
    ...
    'Datatables' => [
        'active' => false,
        'files' => [
            [
                'type' => 'js',
                'asset' => false,
                'location' => '//cdn.datatables.net/1.10.19/js/jquery.dataTables.min.js',
            ],
            [
                'type' => 'js',
                'asset' => false,
                'location' => '//cdn.datatables.net/1.10.19/js/dataTables.bootstrap4.min.js',
            ],
            [
                'type' => 'css',
                'asset' => false,
                'location' => '//cdn.datatables.net/1.10.19/css/dataTables.bootstrap4.min.css',
            ],
        ],
    ],
    ...
],
```

You can add new plugins extending the `plugins` configuration option, using the below structure as example:

```php
'plugins' => [
    ...
    'Plugin Name' => [
        'active' => true,
        'files' => [
            [
                'type' => 'js',
                'asset' => false,
                'location' => '//cdn.plugin.net/plugin.min.js',
            ],
            [
                'type' => 'css',
                'asset' => true,
                'location' => 'css/plugin.min.css',
            ],
        ],
    ],
]
```

The previous example will inject the new plugin on every blade file. The new plugin consists of a Javascript file available via CDN and a stylesheet that will be located using the `asset()` function. Usually, if you have not changed the Laravel `ASSET_URL` the `asset()` function will point to the `public` folder of your Laravel project.

### Pace Plugin Configuration

You can change the Pace plugin theme modifying the `css` file location when using the `CDN` injection.

```php
'location' => '//cdnjs.cloudflare.com/ajax/libs/pace/1.0.2/themes/{{color}}/pace-theme-{{theme}}.min.css',
```

- __Available colors are__: black, blue (default), green, orange, pink, purple, red, silver, white & yellow
- __Available themes are__: barber-shop, big-counter, bounce, center-atom, center-circle, center-radar (default), center-simple, corner-indicator, fill-left, flash, flat-top, loading-bar, mac-osx, minimal
