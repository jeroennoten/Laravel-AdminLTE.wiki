1. First, update the package with the next composer command:

   ```sh
   composer update jeroennoten/laravel-adminlte
   ```

2. Then, update the required AdminLTE assets resources

   > **Note:** if you are using AdminLTE for Laravel 5.x and are upgrading to Laravel 6 version, first delete the folder adminlte inside your `public/vendor` directory.

   In order to publish the new AdminLTE assets, execute the next command:

   ```sh
   php artisan adminlte:update
   ```

3. If you have [published](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/Views-Customization) and modified the default `master.blade.php` file, `page.blade.php` file or any other view provided with this package, you may need to update them too. Please, note there could be huge updates on these views, so it is highly recommended to backup your files previously. To update the views, you may follow next steps:

   - Make a copy (or backup) of the views you have modified, those inside the folder `resources/views/vendor/adminlte`.

   - Publish the new set of views, using the `--force` option to overwrite the existing files.

     ```sh
     php artisan adminlte:install --only=main_views --force
     ```

   - Compare the new installed views with your backup files and redo the modifications you previously did to those views.

4. From time to time, new configuration options may be added or default values may be changed, so it is also a recommendation to verify and update the package configuration file if needed. To update the configuration, you may follow next steps:

   - Make a copy (or backup) of your current package configuration file, the `config/adminlte.php` file.

   - Now, publish the new package configuration file and accept the overwrite warning (or use `--force` option to avoid the warning).

     ```sh
     php artisan adminlte:install --only=config
     ```

   - Compare with your backup configuration file and redo the modifications you previously made.