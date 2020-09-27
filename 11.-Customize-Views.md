If you need full control or customization over the package provided views, you can publish them:

```sh
php artisan adminlte:install --only=main_views
```

Now, you can edit the views in the `resources/views/vendor/adminlte` folder to make any customization you want.

> **Important:** If you publish the package views, it is a recommendation to follow the update procedure explained on section [Updating](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/3.-Updating) if a new version of this package include changes on these views.