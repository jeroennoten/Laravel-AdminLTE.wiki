To use the blade template provided by this package, just create a new blade file and extend the layout with `@extends('adminlte::page')`. The template yields the following main sections:

Section | Description
--------|-------------
`title` | Used to fill the content of the `<title>` tag
`content_header` | Used to fill the header title of the page (above the main content)
`content` | Used to fill all of the page's main content
`footer` | Used to fill the content of the page's footer
`right-sidebar` | Used to fill the content of the right (control) sidebar
`css` | Used to add extra style sheets (inside the `<head>` tag)
`js` | Used to add extra javascript (just before the `</body>` tag)

In fact, all the mentioned sections are optional. As a basic example, your most common blade template could look like the following one:

```blade
@extends('adminlte::page')

@section('title', 'Dashboard')

@section('content_header')
    <h1>Dashboard</h1>
@stop

@section('content')
    <p>Welcome to this beautiful admin panel.</p>
@stop

@section('css')
    <link rel="stylesheet" href="/css/admin_custom.css">
@stop

@section('js')
    <script> console.log('Hi!'); </script>
@stop
```

Now, and as usual, you just return this view from a controller. It is a recommendation to check out [AdminLTE v3](https://adminlte.io/themes/v3/) to find out how to build beautiful content for your admin panel. As a preview, the next image shows what you can get with the previous blade template:

> **Note:** On a fresh **Laravel** installation, and after installing this package, you can replace the `resources/views/welcome.blade.php` file with the previous code for a fast template review.

![AdminLTE Dashboard](https://user-images.githubusercontent.com/63609705/115059437-f1a38d80-9ebc-11eb-8b81-a8a88f9a0698.png)

Also, this package offers default template views for login and register pages which can be used with `@extends('adminlte::auth.login')` and `@extends('adminlte::auth.register')`. Read the [Authentication Views](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/Authentication-Views) for more details.

## Tabbed IFrame Mode

> **Important:** The Tabbed IFrame mode is only available from version `v3.7.0` of this package.

The **IFrame mode** provides the functionality to open sidebar and top navbar items in a tabbed iframe view. You can try it on the [AdminLTE demo site](https://adminlte.io/themes/v3/iframe.html) to see what you can get. To use the `IFrame` mode, you should define your main/welcome/root view as just:

```blade
@extends('adminlte::page', ['iFrameEnabled' => true])
```

The documentation of the configuration options available for this mode can be found on [IFrame Mode Configuration](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/IFrame-Mode-Configuration) link. Please, note all the other blade views of your application should be defined as explained before with the `@extends('adminlte::page')` sentence. Take next image as an example of what you will get:

![AdminLTE IFrame](https://user-images.githubusercontent.com/63609705/129410838-8a09f62d-4a39-428d-adc7-483e4c216545.png)

> **Note:** The previous image was obtained from a fresh **Laravel** installation (after installing this package), by just replacing the `resources/views/welcome.blade.php` file with `@extends('adminlte::page', ['iFrameEnabled' => true])`.