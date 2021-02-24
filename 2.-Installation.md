> **Note:** the next steps are valid for a fresh installation procedure, if you are updating the package, refers to the [Updating](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/3.-Updating) section.

1. On the root folder of your Laravel project, require the package using composer:

   ```sh
   composer require jeroennoten/laravel-adminlte
   ```

2. **(For Laravel 7+ only)** If you want to install the authentication scaffolding, then require the `laravel/ui` package using composer:

   ```sh
   composer require laravel/ui
   php artisan ui vue --auth
   ```

   > **Note:** it is a recommendation to read the [Laravel Authentication Documentation](https://laravel.com/docs/master/authentication) for details about the authentication scaffolding.

3. Finally, install the required package resources using the next command:

   ```sh
   php artisan adminlte:install
   ```

   > You can use **--force** option to overwrite existing files.
   >
   > You can use **--interactive** option to be guided through the process and choose what you want to install.
   > 
   > You can check the installation status of the package resources with the command `php artisan adminlte:status`