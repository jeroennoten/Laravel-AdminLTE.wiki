> [!Caution]
> We're currently in transition to a new online documentation at [Laravel-AdminLTE Documentation](https://jeroennoten.github.io/Laravel-AdminLTE/). As a result of this move, the WIKI pages could be outdated in the future, so we recommend you to read the new online documentation instead.

In the particular case that you need full control or customization over the package views, you can publish them with the next command:

```sh
php artisan adminlte:install --only=main_views
```

Now, you can edit the views in the `resources/views/vendor/adminlte` folder to make any customization you want. As a recommendation, do not publish the views if you are not sure what you are doing, or if you do not expect to change the package original views.

> [!Important]
> If you have published the package views, then these ones won't be updated automatically on a package update procedure and you will need to take care of this manually. It is a recommendation to always follow the update procedure explained on section [Updating](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/Updating), particularly the section [Review the published views](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/Updating#3-review-the-package-published-views-optional), if a new version of this package includes changes on these views.