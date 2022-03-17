The next set of configuration options enables you to change the layout and style of your admin panel.

## Layout

It's possible to change the admin panel layout, you can use a top navigation (navbar) only layout, a boxed layout with sidebar, and also you can enable a fixed mode for the sidebar, the navbar or the footer.

> **Important:** Currently, you cannot use a boxed layout with a fixed navbar or a fixed footer. Also, do not enable `layout_topnav` and `layout_boxed` at the same time. Anything else can be mixed together.

The following config options are available:

- __`layout_topnav`__

  Enables/Disables the top navigation only layout, this will remove the sidebar and put your links at the top navbar. Can't be used with `layout_boxed`.

  > **Note**: When enabling this configuration, the recommendation is to also tune the `classes_topnav_nav` configuration to add class `navbar-expand-md` or `navbar-expand-lg` instead of `navbar-expand`.

- __`layout_boxed`__

  Enables/Disables the boxed layout that stretches width only to 1250px. Can't be used with `layout_topnav`.

- __`layout_fixed_sidebar`__

  Enables/Disables the fixed sidebar mode. Can't be used with `layout_topnav`.

- __`layout_fixed_navbar`__

  Enables/Disables the fixed navbar (top navigation) mode, here you can set to `true` or an `array` for responsive usage. Can't be used with `layout_boxed`.

- __`layout_fixed_footer`__

  Enables/Disables the fixed footer mode, here you can set `true` or an `array` for responsive usage. Can't be used with `layout_boxed`.

- __`layout_dark_mode`__

  > **Important**: This configuration is only available for package versions >= `v3.6.0`.

  Enables/Disables the dark mode, set this option to the boolean `true` to enable the dark mode.

### Responsive Usage

When using an array on the `layout_fixed_navbar` or `layout_fixed_footer` configuration options, you can disable or enable the fixed layout for specific viewport sizes.

The following keys are available to use inside the array, you can set them to `true` or `false`:

Key  | Description
-----|------------
`xs` | Represent screens from 0px to 575.99px width
`sm` | Represent screens from 576px to 767.99px width
`md` | Represent screens from 768px to 991.99px width
`lg` | Represent screens from 992px to 1199.99px width
`xl` | Represent screens from 1200px or more width

__Examples:__

- `['xs' => true, 'lg' => false]`:

  The element will be fixed from mobile to small tablet (<= 991.99px).

- `['lg' => true]`:

  The element will be fixed starting from desktop (>= 992px).

- `['xs' => true, 'md' => false, 'xl' => true]`:

  The element will be fixed for mobile (<= 767.99px) and extra large desktops (>= 1200px) but not for a small tablet and normal desktop (>= 768px & <= 1199.99px)

## Classes

### Authentication Views Classes

You can change the look and behavior of the authentication views (login, register, email verification, etc). The following config options are available:

- __`classes_auth_card`__

  Extra classes for the card box. Classes will be added to element `div.card`.

- __`classes_auth_header`__

  Extra classes for the card box header. Classes will be added to element `div.card-header`.

- __`classes_auth_body`__

  Extra classes for the card box body. Classes will be added to element `div.card-body`.

- __`classes_auth_footer`__

  Extra classes for the card box footer. Classes will be added to element `div.card-footer`.

- __`classes_auth_icon`__

  Extra classes for the input icons (font awesome icons related to input fields).

- __`classes_auth_btn`__

  Extra classes for the submit buttons.

The set of current default values and the look is the next one:

<img src="https://user-images.githubusercontent.com/63609705/115068034-105b5180-9ec8-11eb-8726-80a739615728.png"
     alt="Default Login" width="200" align="right"/>

```php
'classes_auth_card' => 'card-outline card-primary',
'classes_auth_header' => '',
'classes_auth_body' => '',
'classes_auth_footer' => '',
'classes_auth_icon' => '',
'classes_auth_btn' => 'btn-flat btn-primary',
```

However, you can customize the options as you want to get some particular themes, for example:

__Dark Theme__

<img src="https://user-images.githubusercontent.com/63609705/115068280-6f20cb00-9ec8-11eb-8c65-459071874e6c.png"
     alt="Dark Login" width="200" align="right"/>

A dark background with light buttons and icons.

```php
'classes_auth_card' => 'bg-gradient-dark',
'classes_auth_header' => '',
'classes_auth_body' => 'bg-gradient-dark',
'classes_auth_footer' => 'text-center',
'classes_auth_icon' => 'fa-fw text-light',
'classes_auth_btn' => 'btn-flat btn-light',
```

__Lightblue Theme__

<img src="https://user-images.githubusercontent.com/63609705/115068356-89f33f80-9ec8-11eb-849c-2ab80aeb22da.png"
     alt="Lightblue Login" width="200" align="right"/>

A lightblue header background with lightblue icons.

```php
'classes_auth_card' => '',
'classes_auth_header' => 'bg-gradient-info',
'classes_auth_body' => '',
'classes_auth_footer' => 'text-center',
'classes_auth_icon' => 'fa-lg text-info',
'classes_auth_btn' => 'btn-flat btn-primary',
```

### Admin Panel Classes

You can change the look and behavior of the admin panel, you can add extra classes to body, brand, sidebar, sidebar navigation, top navigation and top navigation container.

The following config options are available:

- __`classes_body`__

  Extra classes for the body. From version `v3.8.0` you may use the experimental `sidebar-hidden` class to hide the sidebar.

- __`classes_brand`__

  Extra classes for the brand. Classes will be added to element `a.navbar-brand` if `layout_topnav` is used, otherwise they will be added to element `a.brand-link`.

- __`classes_brand_text`__

  Extra classes for the brand text. Classes will be added to element `span.brand-text`.

- __`classes_content_header`__

  Classes for the content header container. Classes will be added to the container of element `div.content-header`. If you left this empty, a default class `container` will be used when `layout_topnav` is used, otherwise `container-fluid` will be used as default.

- __`classes_content_wrapper`__

  Classes for content wrapper container. Classes will be added to the container of element `div.content-wrapper`.

- __`classes_content`__

  Classes for the content container. Classes will be added to the container of element `div.content`. If you left this empty, a default class `container` will be used when `layout_topnav` is used, otherwise `container-fluid` will be used as default.

- __`classes_sidebar`__

  Extra classes for sidebar. Classes will be added to element `aside.main-sidebar`. There are some built-in classes you can use here to customize the sidebar theme:

  - __`sidebar-dark-<color>`__
  - __`sidebar-light-<color>`__

  Where `<color>` is an [AdminLTE available color](https://adminlte.io/themes/v3/pages/UI/general.html).

- __`classes_sidebar_nav`__

  Extra classes for the sidebar navigation. Classes will be added to element `ul.nav.nav-pills.nav-sidebar`. There are some built-in classes that you can use here:

  - __`nav-child-indent`__ to indent the child items.
  - __`nav-compact`__ to get a compact nav style.
  - __`nav-flat`__ to get a flat nav style.
  - __`nav-legacy`__ to get a legacy v2 nav style.

- __`classes_topnav`__

  Extra classes for the top navigation bar. Classes will be added to element `nav.main-header.navbar`. There are some built-in classes you can use here to customize the topnav theme:

  - __`navbar-<color>`__

  Where `<color>` is an [AdminLTE available color](https://adminlte.io/themes/v3/pages/UI/general.html).

  > **Note:** The recommendation is to combine the classes `navbar-<color>` with `navbar-dark` or `navbar-light`.

- __`classes_topnav_nav`__

  Extra classes for the top navigation. Classes will be added to element `nav.main-header.navbar`. When enabling `layout_topnav` the recommendation is to use `navbar-expand-md` to get items auto collapsed into a menu button on low screen sizes. Otherwise, stay with `navbar-expand` class.

- __`classes_topnav_container`__

  Extra classes for top navigation bar container. Classes will be added to the `div` wrapper inside element `nav.main-header.navbar`.

## Sidebar

You can modify the sidebar properties, for example you can disable the collapsed mini sidebar mode, start with a collapsed sidebar, enable sidebar auto collapse on a specific screen size, enable sidebar collapse remember option, change the scrollbar theme or auto hide option, disable the sidebar navigation accordion and change the sidebar animation speed.

The following configuration options are available:

- __`sidebar_mini`__

  Enables/Disables the collapsed mini sidebar mode. Use the `'lg'` token to enable the sidebar mini mode for desktop and bigger screens (>= 992px), use the `'md'` token to enable it for small tablet and bigger screens (>= 768px), use the `'xs'` token to always enable the sidebar mini mode, or disable the sidebar mini mode with a `null` value.

  > **Important:** for package versions under or equal to `v3.6.0` you need to use `true` in replacement of the `'lg'` token. Also, `'xs'` token is only available for package versions greater than `v3.6.0`.

- __`sidebar_collapse`__

  Enables/Disables the collapsed mode by default. If you set this option to `true` the sidebar will start on the collapsed mode.

- __`sidebar_collapse_auto_size`__

  Enables/Disables auto collapse of the sidebar by setting a minimum width bound to trigger the auto collapse. The accepted values are: `false` to disable the feature or an `integer` value representing the minimum width bound.

- __`sidebar_collapse_remember`__

  Enables/Disables the collapse remember script. If you set this option to `true` the state of the sidebar will be keep between page reloads.

- __`sidebar_collapse_remember_no_transition`__

  Enables/Disables the transition animation effect for the sidebar after a page reload. This option will only have effect if `sidebar_collapse_remember` option is enabled.

- __`sidebar_scrollbar_theme`__

  Changes the sidebar vertical scrollbar theme used when sidebar is on the fixed mode. Possible values are: `'os-theme-light'`, `'os-theme-dark'` or `'os-theme-none'` to hide the scrollbar.

- __`sidebar_scrollbar_auto_hide`__

  Changes the sidebar scrollbar auto hide trigger action. This option controls the possibility to hide the visible scrollbars automatically after a certain action. The possible values are:

  - `'never'` or `'n'`: The scrollbars never get hidden automatically.
  - `'scroll'` or `'s'`: The scrollbars get hidden automatically after a scroll.
  - `'leave'` or `'l'`: The scrollbars get hidden automatically after the mouse has left the host-element.
  - `'move'` or `'m'`: The scrollbars get hidden automatically after a scroll and after the mouse has stopped moving.

- __`sidebar_nav_accordion`__

  Enables/Disables the sidebar accordion navigation feature. When enabled, any open menu will be collapsed when expanding another one.

- __`sidebar_nav_animation_speed`__

  Changes the sidebar slide up/down animation speed (in milliseconds).

## Control Sidebar (Right Sidebar)

Here you have the option to enable a right sidebar. When active, you can use the `@section('right-sidebar')` section to setup his content. The icon you configure will be displayed at the end of the top menu, and will show/hide the sidebar. The slide option will slide the sidebar over the content, while `false` will push the content without animation. You can also choose the sidebar theme (dark or light).

The following configuration options are available:

- __`right_sidebar`__

  Enables/Disables the right (control) sidebar.

- __`right_sidebar_icon`__

  Changes the icon for the right sidebar toggle button in the top navigation menu.

- __`right_sidebar_theme`__

  Changes the theme of the right sidebar, the following options are available: `'dark'` or `'light'`.

- __`right_sidebar_slide`__

  Enables/Disables the slide animation.

- __`right_sidebar_push`__

  Enables/Disables push the content instead of overlay for the right sidebar.

- __`right_sidebar_scrollbar_theme`__

  Change the right sidebar scrollbar theme. Possible values are: `'os-theme-light'` (default), `'os-theme-dark'` or `'os-theme-none'` to hide the scrollbar.

- __`right_sidebar_scrollbar_auto_hide`__

  Changes the sidebar scrollbar auto hide trigger action. This option controls the possibility to hide the visible scrollbars automatically after a certain action. Default value is `'l'`. The possible values are:

  - `'never'` or `'n'`: The scrollbars never get hidden automatically.
  - `'scroll'` or `'s'`: The scrollbars get hidden automatically after a scroll.
  - `'leave'` or `'l'`: The scrollbars get hidden automatically after the mouse has left the host-element.
  - `'move'` or `'m'`: The scrollbars get hidden automatically after a scroll and after the mouse has stopped moving.