If you need full control or customization over the package provided views, you can publish them with the next command:

```sh
php artisan adminlte:install --only=main_views
```

Now, you can edit the views in the `resources/views/vendor/adminlte` folder to make any customization you want. As a recommendation, do not publish the views if you are not sure what you doing or do not expect to change the package original views.

> **Important:** If you have published the package views, these ones won't be updated automatically on a package update and you will need to apply a manually update procedure. It is a recommendation to follow the update procedure (particularly the **step 3**) explained on section [Updating](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/Updating) if a new version of this package include changes on these views.