> **Important:** The blade-x components are only supported with **Laravel >= 7.X** versions.

This package provides some [blade-x components](https://laravel.com/docs/8.x/blade#components) with `AdminLTE` style that you can use. The components are split into three main categories: **form**, **tool** and **widget**.

Category | Components
---------|-----------
[Form](#121-form-components) | [InputGroup](#input-group-component), [Button](#button), [DateRange](#daterange), [Input](#input), [InputColor](#inputcolor), [InputDate](#inputdate), [InputFile](#inputfile), [InputSlider](#inputslider), [InputSwitch](#inputswitch), [Select](#select), [Select2](#select2), [SelectBs](#selectbs), [Textarea](#textarea), [TextEditor](#texteditor)
[Tool](#122-tool-components) | [Datatables](#datatables), [Modal](#modal)
[Widget](#123-widget-components) | [Alert](#alert), [Callout](#callout), [Card](#card), [Info Box](#info-box), [ProfileColItem](#profile-col-item-profile-row-item), [ProfileRowItem](#profile-col-item-profile-row-item), [ProfileWidget](#profile-widget), [Progress](#progress), [Small Box](#small-box)

# 12.1 Form Components

These components are expected to be used within a `form` element.

### Input Group Component

Represents an empty input group to easily extend form controls by adding text, icons, or buttons on either side of textual inputs, custom selects, and custom file inputs. This component is not intended to be used, but provides a base layout and some properties that other components will extend. The component yields an `input_group_item` section that other components (like an `input`, `select` or `textarea`) may use to extend the layout. At next, you can see the list of supported attributes:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
disable-feedback | Disables the invalid feedback notification for the input group | any | `null` | no
label | The label for the input group | string | `null` | no
label-class | Classes for the label container (to customize the label) | string | `null` | no
name | The `name` and `id` attribute for the input group item | string | - | **yes**
size | The input group size (you can specify `sm` or `lg` values only) | string | `null` | no
top-class | Classes for the `form-group` container (to customize the main container) | string | `null` | no

You should note that all the components that extends from this one will have the previous attributes available on they interface. This component also defines two **slots** that are used to push the input group `add-ons`:

- **prependSlot**: Use this slot to prepend an add-on in the input group item.
- **appendSlot**: Use this slot to append an add-on in the input group item.

### Button

Represents an `AdminLTE` styled button. The following attributes are available:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
icon | A `fontawesome` icon for the button | string | `null` | no
label | The visible label (text) for the button | string | `null` | no
theme | The `AdminLTE` button style theme: primary, info, danger, etc. | string | `'default'` | no
type | The button type (`button`, `submit` or `reset`) | string | `'button'` | no

Any other attribute you define will be directly inserted into the underlying `button` tag. You can, for example, define a `class`, `onclick`, `title` or any other attribute you may need. Some examples:

```blade
{{-- Minimal --}}
<x-adminlte-button label="Button"/>

{{-- Disabled --}}
<x-adminlte-button label="Disabled" theme="dark" disabled/>

{{-- Themes + icons --}}
<x-adminlte-button label="Primary" theme="primary" icon="fas fa-key"/>
<x-adminlte-button label="Secondary" theme="secondary" icon="fas fa-hashtag"/>
<x-adminlte-button label="Info" theme="info" icon="fas fa-info-circle"/>
<x-adminlte-button label="Warning" theme="warning" icon="fas fa-exclamation-triangle"/>
<x-adminlte-button label="Danger" theme="danger" icon="fas fa-ban"/>
<x-adminlte-button label="Success" theme="success" icon="fas fa-thumbs-up"/>
<x-adminlte-button label="Dark" theme="dark" icon="fas fa-adjust"/>

{{-- Types --}}
<x-adminlte-button class="btn-flat" type="submit" label="Submit" theme="success" icon="fas fa-lg fa-save"/>
<x-adminlte-button class="btn-lg" type="reset" label="Reset" theme="outline-danger" icon="fas fa-lg fa-trash"/>
<x-adminlte-button class="btn-sm bg-gradient-info" type="button" label="Help" icon="fas fa-lg fa-question"/>

{{-- Icons Only --}}
<x-adminlte-button theme="primary" icon="fab fa-fw fa-lg fa-facebook-f"/>
<x-adminlte-button theme="info" icon="fab fa-fw fa-lg fa-twitter"/>
```

![Button Component](https://user-images.githubusercontent.com/63609705/97652882-3d14cd00-1a3e-11eb-9fa1-90519ce6a3f2.png)

### DateRange

> **Important:** This component requires the [Date Range Picker](https://www.daterangepicker.com/) and [Moment](https://momentjs.com/) plugins, so be sure to first enable these plugins on the package configuration file. Read more on the [plugins configuration section](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/9.-Other-Configuration#91-plugins). Both plugins can be installed locally using `php artisan adminlte:plugins install --plugin=daterangepicker` command, after that you will need to include the plugins files on the configuration file.

Represents a **date-range** selector. This component extends from the [Input Group Component](#input-group-component), so all the attributes from it will be inherited. The component also defines next additional attributes:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
config | Array with the plugin configuration parameters | array | `[]` | no
enable-default-ranges | Enables a default set of ranges option. The string value, if any, will be used as the initial date range | string | null | no

With the `enable-default-ranges` you can configure the initial date range assigning a string to the option. The current set of accepted values are: `'Today'`, `'Yesterday'`, `'Last 7 Days'`, `'Last 30 Days'`, `'This Month'` or `'Last Month'`.

The available configuration (for the `config` option) are those explained on the [plugin documentation](https://www.daterangepicker.com/#options). You can assign a `javascript` expression to a particular configuration prepending the `js:` string token. All other attributes you define will be inserted directly on the underlying `input` element. Some examples:

> **Note**: You can always make all the configuration from `Javascript/jQuery` using the `name` property of the component as the selector for the `id` attribute, instead of using the `config` property of the component.

```blade
{{-- Minimal --}}
<x-adminlte-date-range name="drBasic"/>

{{-- Disabled with predefined config --}}
@php
$config = [
    "timePicker" => true,
    "startDate" => "js:moment().subtract(6, 'days')",
    "endDate" => "js:moment()",
    "locale" => ["format" => "YYYY-MM-DD HH:mm"],
];
@endphp
<x-adminlte-date-range name="drDisabled" :config="$config" disabled/>

{{-- Prepend slot and custom ranges enables --}}
<x-adminlte-date-range name="drCustomRanges" enable-default-ranges="Last 30 Days">
    <x-slot name="prependSlot">
        <div class="input-group-text bg-gradient-info">
            <i class="fas fa-calendar-alt"></i>
        </div>
    </x-slot>
</x-adminlte-date-range>

{{-- Label and placeholder --}}
<x-adminlte-date-range name="drPlaceholder" placeholder="Select a date range..."
    label="Date Range">
    <x-slot name="prependSlot">
        <div class="input-group-text bg-gradient-danger">
            <i class="far fa-lg fa-calendar-alt"></i>
        </div>
    </x-slot>
</x-adminlte-date-range>
@push('js')<script>$(() => $("#drPlaceholder").val(''))</script>@endpush

{{-- SM size with single date/time config --}}
@php
$config = [
    "singleDatePicker" => true,
    "showDropdowns" => true,
    "startDate" => "js:moment()",
    "minYear" => 2000,
    "maxYear" => "js:parseInt(moment().format('YYYY'),10)",
    "timePicker" => true,
    "timePicker24Hour" => true,
    "timePickerSeconds" => true,
    "cancelButtonClasses" => "btn-danger",
    "locale" => ["format" => "YYYY-MM-DD HH:mm:ss"],
];
@endphp
<x-adminlte-date-range name="drSizeSm" label="Date/Time" size="sm" :config="$config">
    <x-slot name="appendSlot">
        <div class="input-group-text bg-dark">
            <i class="fas fa-calendar-day"></i>
        </div>
    </x-slot>
</x-adminlte-date-range>

{{-- LG size with some config and add-ons --}}
@php
$config = [
    "showDropdowns" => true,
    "startDate" => "js:moment()",
    "endDate" => "js:moment().subtract(1, 'days')",
    "minYear" => 2000,
    "maxYear" => "js:parseInt(moment().format('YYYY'),10)",
    "timePicker" => true,
    "timePicker24Hour" => true,
    "timePickerIncrement" => 30,
    "locale" => ["format" => "YYYY-MM-DD HH:mm"],
    "opens" => "center",
];
@endphp
<x-adminlte-date-range name="drSizeLg" label="Date/Time Range" label-class="text-primary"
    size="lg" :config="$config">
    <x-slot name="prependSlot">
        <div class="input-group-text text-primary">
            <i class="fas fa-lg fa-calendar-alt"></i>
        </div>
    </x-slot>
    <x-slot name="appendSlot">
        <x-adminlte-button theme="outline-primary" label="Review" icon="fas fa-lg fa-clipboard-check"/>
    </x-slot>
</x-adminlte-date-range>
```

![Date Range Component](https://user-images.githubusercontent.com/63609705/96505494-93a72d80-122c-11eb-86f1-195208a8e162.png)

### Input

Represents an input element. This component extends from the [Input Group Component](#input-group-component), so all the attributes from it will be inherited. There are no extra attributes defined for this component, but you are able to set any attribute you usually will use on an `input` html element without any problem. Some examples:

```blade
{{-- Minimal --}}
<x-adminlte-input name="iBasic"/>

{{-- Email type --}}
<x-adminlte-input name="iMail" type="email" placeholder="mail@example.com"/>

{{-- With label and main class --}}
<x-adminlte-input name="iLabel" label="Label" placeholder="placeholder" top-class="col-md-6"/>

{{-- With prepend slot --}}
<x-adminlte-input name="iUser" label="User" placeholder="username" label-class="text-lightblue">
    <x-slot name="prependSlot">
        <div class="input-group-text">
            <i class="fas fa-user text-lightblue"></i>
        </div>
    </x-slot>
</x-adminlte-input>

{{-- With append slot, number type and sm size --}}
<x-adminlte-input name="iNum" label="Number" placeholder="number" type="number"
    size="sm" min=1 max=10>
    <x-slot name="appendSlot">
        <div class="input-group-text bg-dark">
            <i class="fas fa-hashtag"></i>
        </div>
    </x-slot>
</x-adminlte-input>

{{-- With multiple slots, lg size and feedback disabled --}}
<x-adminlte-input name="iSearch" label="Search" placeholder="search" size="lg" disable-feedback>
    <x-slot name="appendSlot">
        <x-adminlte-button theme="outline-danger" label="Go!"/>
    </x-slot>
    <x-slot name="prependSlot">
        <div class="input-group-text text-danger">
            <i class="fas fa-search"></i>
        </div>
    </x-slot>
</x-adminlte-input>
```

![Input Component](https://user-images.githubusercontent.com/63609705/95764164-756a8c00-0c86-11eb-846b-93b40b693a67.png)

### InputColor

> **Important:** This component requires the [Bootstrap Colorpicker](https://itsjavi.com/bootstrap-colorpicker/index.html) plugin, so be sure to first enable the plugin on the package configuration file. Read more on the [plugins configuration section](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/9.-Other-Configuration#91-plugins). The plugin can be installed locally using `php artisan adminlte:plugins install --plugin=bootstrapColorpicker` command, after that you will need to include the plugins files on the configuration file.

Represents a **color picker** input. This component extends from the [Input Group Component](#input-group-component), so all the attributes from it will be inherited. When you enable an `addon` icon, the icon color will automatically be set to show the one picked. The component also defines next additional attributes:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
config | Array with the plugin configuration parameters | array | `[]` | no

The available configuration are those explained on the [plugin documentation](https://itsjavi.com/bootstrap-colorpicker/module-options.html). All other attributes you define will be inserted directly on the underlying `input` element, so you can also use the `data-*` attributes to configure the plugin. Some examples:

> **Note**: You can always make all the configuration from `Javascript/jQuery` using the `name` property of the component as the selector for the `id` attribute, instead of using the `config` property of the component.

```blade
{{-- Minimal --}}
<x-adminlte-input-color name="icBasic"/>

{{-- Disabled with predefined value --}}
<x-adminlte-input-color name="icDisabled" value="rgb(50, 100, 50)" disabled/>

{{-- Append slot and data-* config --}}
<x-adminlte-input-color name="icAddon" data-color="rgb(50, 100, 150)" data-format='hex' data-horizontal=true>
    <x-slot name="appendSlot">
        <div class="input-group-text">
            <i class="fas fa-lg fa-square"></i>
        </div>
    </x-slot>
</x-adminlte-input-color>

{{-- Label and placeholder --}}
<x-adminlte-input-color name="icPlaceholder" placeholder="Select a color..." label="Color">
    <x-slot name="prependSlot">
        <div class="input-group-text bg-gradient-light">
            <i class="fas fa-lg fa-tint"></i>
        </div>
    </x-slot>
</x-adminlte-input-color>

{{-- SM size with custom config --}}
@php
$config = [
    "color" => "#000000",
    "horizontal" => true,
    "format" => null,
];
@endphp
<x-adminlte-input-color name="icSizeSm" label="Fill Color" size="sm" :config="$config">
    <x-slot name="appendSlot">
        <div class="input-group-text bg-white">
            <i class="fas fa-lg fa-fill"></i>
        </div>
    </x-slot>
</x-adminlte-input-color>

{{-- LG size with predefined color extension --}}
@php
$config = [
    "extensions" => [
        [
            "name" => 'swatches',
            "options" => [
                "colors" => [
                    'black'   => '#000000',
                    'gray'    => '#888888',
                    'white'   => '#ffffff',
                    'red'     => '#ff0000',
                    'default' => '#777777',
                    'primary' => '#337ab7',
                    'success' => '#5cb85c',
                    'info'    => '#5bc0de',
                    'warning' => '#f0ad4e',
                    'danger'  => '#d9534f'
                ],
                "namesAsValues" => true,
            ]
        ]
    ]
];
@endphp
<x-adminlte-input-color name="icSizeLg" placeholder="Choice a color..."
    label="Brush Color" label-class="text-primary" size="lg" :config="$config">
    <x-slot name="appendSlot">
        <div class="input-group-text">
            <i class="fas fa-lg fa-brush"></i>
        </div>
    </x-slot>
</x-adminlte-input-color>
```

![Input Color Component](https://user-images.githubusercontent.com/63609705/96945119-23f6a400-14b3-11eb-8402-3266c9b8bf23.png)

### InputDate

> **Important:** This component requires the [Tempus Dominus](https://tempusdominus.github.io/bootstrap-4/) and [Moment](https://momentjs.com/) plugins, so be sure to first enable these plugins on the package configuration file. Read more on the [plugins configuration section](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/9.-Other-Configuration#91-plugins). Both plugins can be installed locally using `php artisan adminlte:plugins install --plugin=tempusdominusBootstrap4` command, after that you will need to include the plugins files on the configuration file.

Represents a **date and time** selector. This component extends from the [Input Group Component](#input-group-component), so all the attributes from it will be inherited. The component also defines next additional attributes:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
config | Array with the plugin configuration parameters | array | `[]` | no

The available configuration (for the `config` option) are those explained on the [plugin documentation](https://tempusdominus.github.io/bootstrap-4/Options/). You can assign a `javascript` expression to a particular configuration prepending the `js:` string token. All other attributes you define will be inserted directly on the underlying `input` element. Some examples:

> **Note**: You can always make all the configuration from `Javascript/jQuery` using the `name` property of the component as the selector for the `id` attribute, instead of using the `config` property of the component.

```blade
{{-- Minimal --}}
<x-adminlte-input-date name="idBasic"/>

{{-- Disabled with predefined value --}}
@php
$config = ['format' => 'YYYY-MM-DD'];
@endphp
<x-adminlte-input-date name="idDisabled" value="2020-10-04" :config="$config" disabled/>

{{-- Placeholder, time only and prepend icon --}}
@php
$config = ['format' => 'LT'];
@endphp
<x-adminlte-input-date name="idTimeOnly" :config="$config" placeholder="Choose a time...">
    <x-slot name="prependSlot">
        <div class="input-group-text bg-gradient-info">
            <i class="fas fa-clock"></i>
        </div>
    </x-slot>
</x-adminlte-input-date>

{{-- Placeholder, date only and append icon --}}
@php
$config = ['format' => 'L'];
@endphp
<x-adminlte-input-date name="idDateOnly" :config="$config" placeholder="Choose a date...">
    <x-slot name="appendSlot">
        <div class="input-group-text bg-gradient-danger">
            <i class="fas fa-calendar-alt"></i>
        </div>
    </x-slot>
</x-adminlte-input-date>

{{-- With Label --}}
@php
$config = ['format' => 'DD/MM/YYYY HH:mm'];
@endphp
<x-adminlte-input-date name="idLabel" :config="$config" placeholder="Choose a date..."
    label="Datetime" label-class="text-primary">
    <x-slot name="appendSlot">
        <x-adminlte-button theme="outline-primary" icon="fas fa-lg fa-birthday-cake"
            title="Set to Birthday"/>
    </x-slot>
</x-adminlte-input-date>

{{-- SM size, restricted to current month and week days --}}
@php
$config = [
    'format' => 'YYYY-MM-DD HH.mm',
    'dayViewHeaderFormat' => 'MMM YYYY',
    'minDate' => "js:moment().startOf('month')",
    'maxDate' => "js:moment().endOf('month')",
    'daysOfWeekDisabled' => [0, 6],
];
@endphp
<x-adminlte-input-date name="idSizeSm" label="Working Datetime" size="sm" :config="$config"
    placeholder="Choose a working day...">
    <x-slot name="appendSlot">
        <div class="input-group-text bg-dark">
            <i class="fas fa-calendar-day"></i>
        </div>
    </x-slot>
</x-adminlte-input-date>

{{-- LG size with multiple datetimes --}}
@php
$config = [
    'allowMultidate' => true,
    'multidateSeparator' => ',',
    'format' => 'DD MMM YYYY',
];
@endphp
<x-adminlte-input-date name="idSizeLg" label="Multiple Datetimes" label-class="text-danger"
    size="lg" placeholder="Multidate..." :config="$config">
    <x-slot name="prependSlot">
        <div class="input-group-text bg-white">
            <i class="far fa-lg fa-calendar-alt text-danger"></i>
        </div>
    </x-slot>
</x-adminlte-input-date>
```

![Input Date Component](https://user-images.githubusercontent.com/63609705/98143189-897d6400-1ea7-11eb-8192-5603ede89cd2.png)

### InputFile

> **Important:** This component requires the [bs-custom-file-input](https://github.com/Johann-S/bs-custom-file-input#readme) plugin, so be sure to first enable it on the package configuration file. Read more on the [plugins configuration section](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/9.-Other-Configuration#91-plugins). The plugin can be installed locally using `php artisan adminlte:plugins install --plugin=bsCustomFileInput` command.

Represents a file input element. This component extends from the [Input Group Component](#input-group-component), so all the attributes from it will be inherited. The component also defines next additional attributes:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
legend | A legend to replace the default `Browse` text | string | `null` | no
placeholder | The placeholder for the input file box | string | `''` | no

All other attributes you define will be inserted directly on the underlying `input[type='file']` element, so you can use the standard attributes too (like `accept` or `multiple`). Some examples:

```blade
{{-- Minimal --}}
<x-adminlte-input-file name="ifMin"/>

{{-- Placeholder, sm size and prepend icon --}}
<x-adminlte-input-file name="ifPholder" size='sm' placeholder="Choose a file...">
    <x-slot name="prependSlot">
        <div class="input-group-text bg-lightblue">
            <i class="fas fa-upload"></i>
        </div>
    </x-slot>
</x-adminlte-input-file>

{{-- With label and feedback disabled --}}
<x-adminlte-input-file name="ifLabel" label="Upload file" placeholder="Choose a file..."
    disable-feedback/>

{{-- With multiple slot, multiple files and other customizations --}}
<x-adminlte-input-file name="ifMultiple" label="Upload files" placeholder="Choose multiple files..."
    size="lg" legend="Choose" multiple>
    <x-slot name="appendSlot">
        <x-adminlte-button theme="primary" label="Upload"/>
    </x-slot>
    <x-slot name="prependSlot">
        <div class="input-group-text text-primary">
            <i class="fas fa-file-upload"></i>
        </div>
    </x-slot>
</x-adminlte-input-file>
```

![Input File Component](https://user-images.githubusercontent.com/63609705/95765070-b2834e00-0c87-11eb-8942-8df453488ae2.png)

### InputSlider

> **Important:** This component requires the [bootstrap-slider](https://github.com/seiyria/bootstrap-slider) plugin, so be sure to first enable the plugin on the package configuration file. Read more on the [plugins configuration section](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/9.-Other-Configuration#91-plugins). The plugin can be installed locally using `php artisan adminlte:plugins install --plugin=bootstrapSlider` command, after that you will need to include the plugins files on the configuration file.

Represents a **slider** input. This component extends from the [Input Group Component](#input-group-component), so all the attributes from it will be inherited. The component also defines next additional attributes:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
color | The slider color. One of the available `html` colors | string | `null` | no
config | Array with the plugin configuration parameters | array | `[]` | no

The available configuration (for `config` attribute) are those explained on the [plugin documentation](https://github.com/seiyria/bootstrap-slider#options). All other attributes you define will be inserted directly on the underlying `input` element, so you can also use the `data-slider-*` attributes to configure the plugin. Also, the standard `value`, `min`, `max`, `step` and `disabled` attributes are mapped as shorcuts of the respective plugin options: `data-slider-value`, `data-slider-min`, `data-slider-max`, `data-slider-step` and `data-slider-enabled`. Some examples:

> **Note**: You can always make all the configuration from `Javascript/jQuery` using the `name` property of the component as the selector for the `id` attribute, instead of using the `config` property of the component.

```blade
{{-- Minimal --}}
<x-adminlte-input-slider name="isMin"/>

{{-- Disabled --}}
<x-adminlte-input-slider name="isDisabled" disabled/>

{{-- With min, max, step and value --}}
<x-adminlte-input-slider name="isMinMax" min=5 max=15 step=0.5 value=11.5 color="purple"/>

{{-- Label, prepend icon and sm size --}}
<x-adminlte-input-slider name="isSizeSm" label="Slider" size='sm'
    color='#3c8dbc' data-slider-handle="square">
    <x-slot name="prependSlot">
        <div class="input-group-text bg-lightblue">
            <i class="fas fa-sliders-h"></i>
        </div>
    </x-slot>
</x-adminlte-input-slider>

{{-- With slots, range mode and lg size --}}
@php
$config = [
    'handle' => 'square',
    'range' => true,
    'value' => [3, 8],
];
@endphp
<x-adminlte-input-slider name="isSizeLg" label='Range' size="lg"
    color='orange' label-class="text-orange" :config="$config">
    <x-slot name="prependSlot">
        <x-adminlte-button theme="warning" icon="fas fa-minus" title="Decrement"/>
    </x-slot>
    <x-slot name="appendSlot">
        <x-adminlte-button theme="warning" icon="fas fa-plus" title="Increment"/>
    </x-slot>
</x-adminlte-input-slider>

{{-- Vertical slider with ticks --}}
@php
$config = [
    'value' => 150,
    'orientation' => 'vertical',
    'ticks' => [0, 100, 200, 300],
    'ticks_labels' => ['$0', '$100', '$200', '$300'],
];
@endphp
<x-adminlte-input-slider name="isVertical" label='Vertical' color='#77dd77'
    label-class="text-olive" :config="$config"/>
```

![Input Slider Component](https://user-images.githubusercontent.com/63609705/97782886-eb219380-1b72-11eb-9ece-054ae1ff4fff.png)

### InputSwitch

> **Important:** This component requires the [Bootstrap Switch](https://bttstrp.github.io/bootstrap-switch/) plugin, so be sure to first enable the plugin on the package configuration file. Read more on the [plugins configuration section](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/9.-Other-Configuration#91-plugins). The plugin can be installed locally using `php artisan adminlte:plugins install --plugin=bootstrapSwitch` command, after that you will need to include the plugins files on the configuration file (only `bootstrap-switch.min.js` file is required).

Represents a **switch** input. This component extends from the [Input Group Component](#input-group-component), so all the attributes from it will be inherited. The component also defines next additional attributes:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
config | Array with the plugin configuration parameters | array | `[]` | no

The available configuration are those explained on the [plugin documentation](https://bttstrp.github.io/bootstrap-switch/options.html). All other attributes you define will be inserted directly on the underlying `input` element, so you can also use the `data-*` attributes to configure the plugin. Some examples:

> **Note**: You can always make all the configuration from `Javascript/jQuery` using the `name` property of the component as the selector for the `id` attribute, instead of using the `config` property of the component.

```blade
{{-- Minimal --}}
<x-adminlte-input-switch name="iswMin"/>

{{-- Disabled --}}
<x-adminlte-input-switch name="iswDisabled" disabled/>

{{-- With colors using data-* config --}}
<x-adminlte-input-switch name="iswColor" data-on-color="success" data-off-color="danger" checked/>

{{-- With custom text using data-* config --}}
<x-adminlte-input-switch name="iswText" data-on-text="YES" data-off-text="NO"
    data-on-color="teal" checked/>

{{-- Label, and prepend icon --}}
<x-adminlte-input-switch name="iswPrepend" label="Switch">
    <x-slot name="prependSlot">
        <div class="input-group-text bg-lightblue">
            <i class="fas fa-toggle-on"></i>
        </div>
    </x-slot>
</x-adminlte-input-switch>

{{-- Label, slots and lg size --}}
@php
$config = [
    'onColor' => 'orange',
    'offColor' => 'dark',
    'inverse' => true,
    'animate' => false,
    'state' => true,
    'labelText' => '<i class="fas fa-2x fa-fw fa-lightbulb text-orange"></i>',
];
@endphp
<x-adminlte-input-switch name="iswSizeLG" label="Switch LG" size='lg' :config="$config">
    <x-slot name="appendSlot">
        <x-adminlte-button icon="fas fa-caret-right" title="On"/>
    </x-slot>
    <x-slot name="prependSlot">
        <x-adminlte-button icon="fas fa-caret-left" title="Off"/>
    </x-slot>
</x-adminlte-input-switch>

{{-- Indeterminate with icon and SM size --}}
@php
$config = [
    'onColor' => 'indigo',
    'offColor' => 'gray',
    'onText' => '1',
    'offText' => '0',
    'indeterminate' => true,
    'labelText' => '<i class="fas fa-power-off text-muted"></i>',
];
@endphp
<x-adminlte-input-switch name="iswSizeSM" label="Switch SM (indeterminate)"
    size='sm' :config="$config" checked/>
```

![Input Switch Component](https://user-images.githubusercontent.com/63609705/97821932-ece27880-1c92-11eb-8a96-93da2761960b.png)

### Select

Represents an option selection element. This component extends from the [Input Group Component](#input-group-component), so all the attributes from it will be inherited. There are no extra attributes defined for this component, but you are able to set any attribute you usually will use on a `select` html element without any problem. Some examples:

```blade
{{-- Minimal --}}
<x-adminlte-select name="selBasic">
    <option>Option 1</option>
    <option disabled>Option 2</option>
    <option selected>Option 3</option>
</x-adminlte-select>

{{-- Disabled --}}
<x-adminlte-select name="selDisabled" disabled>
    <option>Option 1</option>
    <option>Option 2</option>
</x-adminlte-select>

{{-- With prepend slot, lg size, and label --}}
<x-adminlte-select name="selVehicle" label="Vehicle" label-class="text-lightblue" size="lg">
    <x-slot name="prependSlot">
        <div class="input-group-text bg-gradient-info">
            <i class="fas fa-car-side"></i>
        </div>
    </x-slot>
    <option>Vehicle 1</option>
    <option>Vehicle 2</option>
</x-adminlte-select>

{{-- With multiple slots and multiple options --}}
<x-adminlte-select name="selUser" label="User" label-class="text-danger" multiple>
    <x-slot name="prependSlot">
        <div class="input-group-text bg-gradient-red">
            <i class="fas fa-lg fa-user"></i>
        </div>
    </x-slot>
    <x-slot name="appendSlot">
        <x-adminlte-button theme="outline-dark" label="Clear" icon="fas fa-lg fa-ban text-danger"/>
    </x-slot>
    <option>Admin</option>
    <option>Guest</option>
</x-adminlte-select>
```

![Select Component](https://user-images.githubusercontent.com/63609705/95765825-c4192580-0c88-11eb-8359-7cf64fbe3e3d.png)

### Select2

> **Important:** This component requires the [select2](https://select2.org/) and [select2-bootstrap4-theme](https://github.com/ttskch/select2-bootstrap4-theme) plugins, so be sure to first enable these plugins on the package configuration file. Read more on the [plugins configuration section](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/9.-Other-Configuration#91-plugins). Both plugins can be installed locally using `php artisan adminlte:plugins install --plugin=select2` command, after that you will need to include the plugins files on the configuration file.

Represents a **select2** option selector. The plugin includes features like option search and placeholder. This component extends from the [Input Group Component](#input-group-component), so all the attributes from it will be inherited. The component also defines next additional attributes:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
config | Array with the plugin configuration parameters | array | `[]` | no

The available configuration are those explained on the [plugin documentation](https://select2.org/configuration/options-api). All other attributes you define will be inserted directly on the underlying `select` element, so you can also use the [data-* attributes](https://select2.org/configuration/data-attributes) to configure the plugin. Some examples:

> **Note**: You can always make all the configuration from `Javascript/jQuery` using the `name` property of the component as the selector for the `id` attribute, instead of using the `config` property of the component.

```blade
{{-- Minimal --}}
<x-adminlte-select2 name="sel2Basic">
    <option>Option 1</option>
    <option disabled>Option 2</option>
    <option selected>Option 3</option>
</x-adminlte-select2>

{{-- Disabled --}}
<x-adminlte-select2 name="sel2Disabled" disabled>
    <option>Option 1</option>
    <option>Option 2</option>
</x-adminlte-select2>

{{-- With prepend slot, label and data-placeholder config --}}
<x-adminlte-select2 name="sel2Vehicle" label="Vehicle" label-class="text-lightblue"
    size="lg" data-placeholder="Select an option...">
    <x-slot name="prependSlot">
        <div class="input-group-text bg-gradient-info">
            <i class="fas fa-car-side"></i>
        </div>
    </x-slot>
    <option/>
    <option>Vehicle 1</option>
    <option>Vehicle 2</option>
</x-adminlte-select2>

{{-- With multiple slots, and plugin config parameter --}}
@php
    $config = [
        "placeholder" => "Select multiple options...",
        "allowClear" => true,
    ];
@endphp
<x-adminlte-select2 name="sel2Category" label="Categories" label-class="text-danger"
    size='sm' :config="$config" multiple>
    <x-slot name="prependSlot">
        <div class="input-group-text bg-gradient-red">
            <i class="fas fa-tag"></i>
        </div>
    </x-slot>
    <x-slot name="appendSlot">
        <x-adminlte-button theme="outline-dark" label="Clear" icon="fas fa-lg fa-ban text-danger"/>
    </x-slot>
    <option>Sports</option>
    <option>News</option>
    <option>Games</option>
    <option>Science</option>
    <option>Maths</option>
</x-adminlte-select2>
```

![Select2 Component](https://user-images.githubusercontent.com/63609705/95937725-ca092680-0dae-11eb-9650-a083435a150d.png)

### SelectBs

> **Important:** This component requires the [bootstrap-select](https://developer.snapappointments.com/bootstrap-select/) plugin, so be sure to first enable this plugin on the package configuration file. Read more on the [plugins configuration section](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/9.-Other-Configuration#91-plugins). The plugin can be installed manually on the `public/vendor` folder or you can use the `CDN` (read the instructions on the plugin site). Finally, you will need to include the plugins files on the configuration file.

Represents a **bootstrap-select** option selector. The plugin includes features like search, placeholder, and customized options. This component extends from the [Input Group Component](#input-group-component), so all the attributes from it will be inherited. The component also defines next additional attributes:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
config | Array with the plugin configuration parameters | array | `[]` | no

The available configuration are those explained on the [plugin documentation](https://developer.snapappointments.com/bootstrap-select/options/#core-options). All other attributes you define will be inserted directly on the underlying `select` element, so you can also use the `data-* attributes` to configure the plugin (as explained on the site). Some examples:

> **Note**: You can always make all the configuration from `Javascript/jQuery` using the `name` property of the component as the selector for the `id` attribute, instead of using the `config` property of the component.

```blade
{{-- Minimal --}}
<x-adminlte-select-bs name="selBsBasic">
    <option>Option 1</option>
    <option disabled>Option 2</option>
    <option selected>Option 3</option>
</x-adminlte-select-bs>

{{-- Disabled --}}
<x-adminlte-select-bs name="selBsDisabled" disabled>
    <option>Option 1</option>
    <option>Option 2</option>
</x-adminlte-select-bs>

{{-- With prepend slot, label and data-* config --}}
<x-adminlte-select-bs name="selBsVehicle" label="Vehicle" label-class="text-lightblue"
    size="lg" data-title="Select an option..." data-live-search
    data-live-search-placeholder="Search..." data-show-tick>
    <x-slot name="prependSlot">
        <div class="input-group-text bg-gradient-info">
            <i class="fas fa-car-side"></i>
        </div>
    </x-slot>
    <option data-icon="fa fa-fw fa-car">Car</option>
    <option data-icon="fa fa-fw fa-motorcycle">Motorcycle</option>
</x-adminlte-select-bs>

{{-- With multiple slots, plugin config parameter and custom options --}}
@php
    $config = [
        "title" => "Select multiple options...",
        "liveSearch" => true,
        "liveSearchPlaceholder" => "Search...",
        "showTick" => true,
        "actionsBox" => true,
    ];
@endphp
<x-adminlte-select-bs name="selBsCategory" label="Categories" label-class="text-danger"
    size='sm' :config="$config" multiple>
    <x-slot name="prependSlot">
        <div class="input-group-text bg-gradient-red">
            <i class="fas fa-tag"></i>
        </div>
    </x-slot>
    <x-slot name="appendSlot">
        <x-adminlte-button theme="outline-dark" label="Clear" icon="fas fa-lg fa-ban text-danger"/>
    </x-slot>
    <option data-icon="fa fa-fw fa-running text-info" data-subtext="Running">Sports</option>
    <option data-icon="fa fa-fw fa-futbol text-info" data-subtext="Futbol">Sports</option>
    <option data-icon="fa fa-fw fa-newspaper text-danger">News</option>
    <option data-icon="fa fa-fw fa-gamepad text-warning">Games</option>
    <option data-icon="fa fa-fw fa-flask text-primary">Science</option>
    <option data-icon="fa fa-fw fa-calculator text-dark">Maths</option>
</x-adminlte-select-bs>
```

![SelectBs Component](https://user-images.githubusercontent.com/63609705/96183271-08b4f300-0f0d-11eb-841c-dcae6460a25c.png)

### Textarea

Represents a textarea element. This component extends from the [Input Group Component](#input-group-component), so all the attributes from it will be inherited. There are no extra attributes defined for this component, but you are able to set any attribute you usually will use on a `textarea` html element without any problem. Some examples:

```blade
{{-- Minimal with placeholder --}}
<x-adminlte-textarea name="taBasic" placeholder="Insert description..."/>

{{-- Disabled --}}
<x-adminlte-textarea name="taDisabled" disabled>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam quis nibh massa.
</x-adminlte-textarea>

{{-- With prepend slot, sm size and label --}}
<x-adminlte-textarea name="taDesc" label="Description" rows=5 label-class="text-warning"
    size='sm' placeholder="Insert description...">
    <x-slot name="prependSlot">
        <div class="input-group-text bg-dark">
            <i class="fas fa-lg fa-file-alt text-warning"></i>
        </div>
    </x-slot>
</x-adminlte-textarea>

{{-- With slots, sm size and feedback disabled --}}
<x-adminlte-textarea name="taMsg" label="Message" rows=5 size='sm' label-class="text-primary"
    placeholder="Write your message..." disable-feedback>
    <x-slot name="prependSlot">
        <div class="input-group-text">
            <i class="fas fa-lg fa-comment-dots text-primary"></i>
        </div>
    </x-slot>
    <x-slot name="appendSlot">
        <x-adminlte-button theme="primary" icon="fas fa-paper-plane" label="Send"/>
    </x-slot>
</x-adminlte-textarea>
```

![Textarea Component](https://user-images.githubusercontent.com/63609705/95766306-72bd6600-0c89-11eb-9357-8f01e36dd211.png)

### TextEditor

> **Important:** This component requires the [Summernote](https://summernote.org/) plugin, so be sure to first enable the plugin on the package configuration file. Read more on the [plugins configuration section](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/9.-Other-Configuration#91-plugins). The plugin can be installed locally using `php artisan adminlte:plugins install --plugin=summernote` command, after that you will need to include the plugins files (for **Bootstrap 4**) on the configuration file (`summernote-bs4.min.js` and `summernote-bs4.min.css`).

Represents a **WYSIWYG editor**. This component extends from the [Input Group Component](#input-group-component), so all the attributes from it will be inherited. However, the append and prepend slots used for addons are not supported. The component also defines next additional attributes:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
config | Array with the plugin configuration parameters | array | `[]` | no

The available configuration are those explained on the [plugin documentation](https://summernote.org/deep-dive/). All other attributes you define will be inserted directly on the underlying `textarea` element (`disabled` and `placeholder` attributes are supported). Some examples:

> **Note**: You can always make all the configuration from `Javascript/jQuery` using the `name` property of the component as the selector for the `id` attribute, instead of using the `config` property of the component.

```blade
{{-- Minimal --}}
<x-adminlte-text-editor name="teBasic"/>

{{-- Disabled with content --}}
<x-adminlte-text-editor name="teDisabled" disabled>
    <b>Lorem ipsum dolor sit amet</b>, consectetur adipiscing elit.
    <br>
    <i>Aliquam quis nibh massa.</i>
</x-adminlte-text-editor>

{{-- With placeholder, sm size, label and some configuration --}}
@php
$config = [
    "height" => "100",
    "toolbar" => [
        // [groupName, [list of button]]
        ['style', ['bold', 'italic', 'underline', 'clear']],
        ['font', ['strikethrough', 'superscript', 'subscript']],
        ['fontsize', ['fontsize']],
        ['color', ['color']],
        ['para', ['ul', 'ol', 'paragraph']],
        ['height', ['height']],
        ['table', ['table']],
        ['insert', ['link', 'picture', 'video']],
        ['view', ['fullscreen', 'codeview', 'help']],
    ],
]
@endphp
<x-adminlte-text-editor name="teConfig" label="WYSIWYG Editor" label-class="text-danger"
    size="sm" placeholder="Write some text..." :config="$config"/>
```

![Text Editor Component](https://user-images.githubusercontent.com/63609705/97251623-fed1a080-17e6-11eb-9d2c-45166268a94f.png)

# 12.2 Tool Components

### Datatables

> **Important:** This component requires the [Datatables](https://datatables.net/) plugin, so be sure to first enable the plugin on the package configuration file. Read more on the [plugins configuration section](https://github.com/jeroennoten/Laravel-AdminLTE/wiki/9.-Other-Configuration#91-plugins). The plugin can be installed locally using `php artisan adminlte:plugins install --plugin=datatables --plugin=datatablesPlugins` command. The `datatablesPlugins` provides the files for the tool buttons that enable data export, so you can avoid its installation if you won't use they. After installing the plugins, you will need to include the related plugins files on the configuration file, example of this configuration will be provider later.

Represents a **Datatables** table. The component defines the next set of attributes:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
beautify | When enabled, the table cells will be vertically and horizontally centered. | any | `null` | no
bordered | When enabled, borders will be displayed around the table | any | `null` | no
compressed | When enabled, the table will be compressed using less white space between cells and rows | any | `null` | no
config | Array with the plugin configuration parameters | array | `[]` | no
footer-theme | The table footer theme (light or dark) | string | `null` | no
heads | An array with the headers (titles) for the table columns. Each header can be a `string` or an `array` with next properties: **label**, **width** and **no-export** | array | - | **yes**
head-theme | The table head theme (light or dark) | string | `null` | no
hoverable | When enabled, a hover effect will be available for the table rows | any | `null` | no
id | The table identification (`id`) attribute | string | - | **yes**
striped | When enabled, a striped effect will be available for the table rows | any | `null` | no
theme | The table theme (light, dark, primary, secondary, info, warning or danger) | string | `null` | no
with-buttons | When enabled, a set of tool buttons for export the table will be available | any | `null` | no
with-footer | Enables a footer with header cells. The footer can be fully customized using the [footerCallback](https://datatables.net/reference/option/footerCallback) option | any | `null` | no

The available configuration for the `config` attribute are those explained on the [plugin documentation](https://datatables.net/reference/option/). You can define each `header` of the `heads` attribute with an inner array, the next properties are available:

- `label`: for the column title.
- `width`: to define the column width percentage.
- `no-export`: to disable data export for the column (useful for columns with buttons or actions).

All other extra attributes you define will be inserted directly on the underlying `table` element. Some examples:

> **Note**: You can always make all the plugin configuration from `Javascript/jQuery` using the `id` property of the component as the selector for the `id` attribute, instead of using the `config` property of the component.

```blade
{{-- Setup data for datatables --}}
@php
$heads = [
    'ID',
    'Name',
    ['label' => 'Phone', 'width' => 40],
    ['label' => 'Actions', 'no-export' => true, 'width' => 5],
];

$btnEdit = '<button class="btn btn-xs btn-default text-primary mx-1 shadow" title="Edit">
                <i class="fa fa-lg fa-fw fa-pen"></i>
            </button>';
$btnDelete = '<button class="btn btn-xs btn-default text-danger mx-1 shadow" title="Delete">
                  <i class="fa fa-lg fa-fw fa-trash"></i>
              </button>';
$btnDetails = '<button class="btn btn-xs btn-default text-teal mx-1 shadow" title="Details">
                   <i class="fa fa-lg fa-fw fa-eye"></i>
               </button>';

$config = [
    'data' => [
        [22, 'John Bender', '+02 (123) 123456789', '<nobr>'.$btnEdit.$btnDelete.$btnDetails.'</nobr>'],
        [19, 'Sophia Clemens', '+99 (987) 987654321', '<nobr>'.$btnEdit.$btnDelete.$btnDetails.'</nobr>'],
        [3, 'Peter Sousa', '+69 (555) 12367345243', '<nobr>'.$btnEdit.$btnDelete.$btnDetails.'</nobr>'],
    ],
    'order' => [[1, 'asc']],
    'columns' => [null, null, null, ['orderable' => false]],
];
@endphp

{{-- Minimal example / fill data using the component slot --}}
<x-adminlte-datatable id="table1" :heads="$heads">
    @foreach($config['data'] as $row)
        <tr>
            @foreach($row as $cell)
                <td>{!! $cell !!}</td>
            @endforeach
        </tr>
    @endforeach
</x-adminlte-datatable>

{{-- Compressed with style options / fill data using the plugin config --}}
<x-adminlte-datatable id="table2" :heads="$heads" head-theme="dark" :config="$config"
    striped hoverable bordered compressed/>
```

![Datatables Component Example 1](https://user-images.githubusercontent.com/63609705/102668476-c6a56900-416a-11eb-8fcb-4026e69935bb.png)

```blade
{{-- Themes --}}
<x-adminlte-datatable id="table3" :heads="$heads" :config="$config" theme="info" striped hoverable/>

<x-adminlte-datatable id="table4" :heads="$heads" theme="danger" :config="$config"
    striped hoverable/>

<x-adminlte-datatable id="table5" :heads="$heads" :config="$config" theme="light" striped hoverable/>

<x-adminlte-datatable id="table6" :heads="$heads" head-theme="light" theme="dark" :config="$config"
    striped hoverable with-footer footer-theme="light" beautify/>
```

![Datatables Component Example 2](https://user-images.githubusercontent.com/63609705/102668489-cb6a1d00-416a-11eb-80c5-9270105d1611.png)

```blade
{{-- With buttons --}}
<x-adminlte-datatable id="table7" :heads="$heads" head-theme="light" theme="warning" :config="$config"
    striped hoverable with-buttons/>

{{-- With buttons + customization --}}
@php        
$config['dom'] = '<"row" <"col-sm-7" B> <"col-sm-5 d-flex justify-content-end" i> >
                  <"row" <"col-12" tr> >
                  <"row" <"col-sm-12 d-flex justify-content-start" f> >';
$config['paging'] = false;
$config["lengthMenu"] = [ 10, 50, 100, 500];
@endphp

<x-adminlte-datatable id="table8" :heads="$heads" head-theme="dark" class="bg-teal" :config="$config"
    striped hoverable with-buttons/>
```

![Datatables Component Example 3](https://user-images.githubusercontent.com/63609705/102668501-d1f89480-416a-11eb-88bd-5434e6d0ce9c.png)

> **NOTE:** On all the previous examples all the datatables where wrapped inside a `<div class="col-md-6 mb-5"></div>` element.

#### Datatables Plugin Configuration

The plugin configuration to use datatables without the set of `export` buttons may look like this:

```php
'Datatables' => [
    'active' => true,
    'files' => [
        [
            'type' => 'js',
            'asset' => true,
            'location' => 'vendor/datatables/js/jquery.dataTables.min.js',
        ],
        [
            'type' => 'js',
            'asset' => true,
            'location' => 'vendor/datatables/js/dataTables.bootstrap4.min.js',
        ],
        [
            'type' => 'css',
            'asset' => true,
            'location' => 'vendor/datatables/css/dataTables.bootstrap4.min.css',
        ],
    ],
],
```

To use the export buttons (`with-buttons` attribute), you will need also next configuration:

```php
'DatatablesPlugins' => [
    'active' => true,
    'files' => [
        [
            'type' => 'js',
            'asset' => true,
            'location' => 'vendor/datatables-plugins/buttons/js/dataTables.buttons.min.js',
        ],
        [
            'type' => 'js',
            'asset' => true,
            'location' => 'vendor/datatables-plugins/buttons/js/buttons.bootstrap4.min.js',
        ],
        [
            'type' => 'js',
            'asset' => true,
            'location' => 'vendor/datatables-plugins/buttons/js/buttons.html5.min.js',
        ],
        [
            'type' => 'js',
            'asset' => true,
            'location' => 'vendor/datatables-plugins/buttons/js/buttons.print.min.js',
        ],
        [
            'type' => 'js',
            'asset' => true,
            'location' => 'vendor/datatables-plugins/jszip/jszip.min.js',
        ],
        [
            'type' => 'js',
            'asset' => true,
            'location' => 'vendor/datatables-plugins/pdfmake/pdfmake.min.js',
        ],
        [
            'type' => 'js',
            'asset' => true,
            'location' => 'vendor/datatables-plugins/pdfmake/vfs_fonts.js',
        ],
        [
            'type' => 'css',
            'asset' => true,
            'location' => 'vendor/datatables-plugins/buttons/css/buttons.bootstrap4.min.css',
        ],
    ],
],
```

### Modal

Represents an `AdminLTE` modal notification. The following attributes are available:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
disable-animations | Disables the show/hide modal fade animations | any | `null` | no
icon | A `fontawesome` icon for the modal header | string | `null` | no
id | The modal `id` attribute, used to target the modal and show it | string | - | **yes**
scrollable | Enables a scrollable modal. Use this when the modal content is large | any | `null` | no
size | The modal size (`sm`, `lg` or `xl`). | string | `null` | no
static-backdrop | Enables a static backdrop. The modal will not close when clicking outside it | any | `null` | no
theme | The modal theme: light, dark, primary, secondary, info, success, warning, danger or any other `AdminLTE` color like lighblue or teal | string | `null` | no
title | The title for the modal header | string | `null` | no
v-centered | Enables a vertically centered modal | any | `null` | no

Any other attribute you define will be directly inserted into the underlying `div.modal` element. You can, for example, define a `class`, `onclick`, or any other attribute you may need.

The modal also define the next extra **slot** (the main slot is used for the modal body content):
- **footerSlot**: Use this slot to customize the modal footer.

Some examples:

```blade
{{-- Minimal --}}
<x-adminlte-modal id="modalMin" title="Minimal"/>
{{-- Example button to open modal --}}
<x-adminlte-button label="Open Modal" data-toggle="modal" data-target="#modalMin"/>
```
![Minimal Modal Component](https://user-images.githubusercontent.com/63609705/99207239-36a38680-279c-11eb-8112-a0423d6486a9.png)

```blade
{{-- Themed --}}
<x-adminlte-modal id="modalPurple" title="Theme Purple" theme="purple"
    icon="fas fa-bolt" size='lg' disable-animations>
    This is a purple theme modal without animations.
</x-adminlte-modal>
{{-- Example button to open modal --}}
<x-adminlte-button label="Open Modal" data-toggle="modal" data-target="#modalPurple" class="bg-purple"/>
```
![Themed Modal Component](https://user-images.githubusercontent.com/63609705/99207241-3905e080-279c-11eb-824d-fc7c8e0f8e5f.png)

```blade
{{-- Custom --}}
<x-adminlte-modal id="modalCustom" title="Account Policy" size="lg" theme="teal"
    icon="fas fa-bell" v-centered static-backdrop scrollable>
    <div style="height:800px;">Read the account policies...</div>
    <x-slot name="footerSlot">
        <x-adminlte-button class="mr-auto" theme="success" label="Accept"/>
        <x-adminlte-button theme="danger" label="Dismiss" data-dismiss="modal"/>
    </x-slot>
</x-adminlte-modal>
{{-- Example button to open modal --}}
<x-adminlte-button label="Open Modal" data-toggle="modal" data-target="#modalCustom" class="bg-teal"/>
```
![Custom Modal Component](https://user-images.githubusercontent.com/63609705/99207247-3a370d80-279c-11eb-8ee1-d321d8c704dd.png)

# 12.3 Widget Components

### Alert

Represents an `AdminLTE` styled alert notification. The following attributes are available:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
icon | A `fontawesome` icon for the alert | string | `null` | no
dismissable | Setup the alert as dismissable (can be closed) | any | `null` | no
theme | An `AdminLTE` theme: dark, light, primary, secondary, info, success, warning or danger | string | `'info'` | no
title | The title for the alert | string | `null` | no

Any other attribute you define will be directly inserted into the underlying `div.alert` element. You can, for example, define a `class`, `onclick`, `id` or any other attribute you may need. Some examples:

```blade
{{-- Minimal --}}
<x-adminlte-alert>Minimal example</x-adminlte-alert>

{{-- Themes --}}
<x-adminlte-alert theme="light" title="Tip">
    Light theme alert!
</x-adminlte-alert>
<x-adminlte-alert theme="dark" title="Important">
    Dark theme alert!
</x-adminlte-alert>
<x-adminlte-alert theme="primary" title="Primary Notification">
    Primary theme alert!
</x-adminlte-alert>
<x-adminlte-alert theme="secondary" title="Secondary Notification">
    Secondary theme alert!
</x-adminlte-alert>
<x-adminlte-alert theme="success" title="Success">
    Success theme alert!
</x-adminlte-alert>
<x-adminlte-alert theme="warning" title="Warning">
    Warning theme alert!
</x-adminlte-alert>
<x-adminlte-alert theme="danger" title="Danger">
    Danger theme alert!
</x-adminlte-alert>

{{-- Custom --}}
<x-adminlte-alert class="bg-teal text-uppercase" icon="fa fa-lg fa-thumbs-up" title="Done" dismissable>
    Your payment was complete!
</x-adminlte-alert>
```

![Alert Component](https://user-images.githubusercontent.com/63609705/98409019-e9633e80-2050-11eb-8e80-5478cdc8447e.png)

### Callout

Represents an `AdminLTE` styled callout notification. The following attributes are available:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
icon | A `fontawesome` icon for the callout | string | `null` | no
theme | An `AdminLTE` theme: info, success, warning or danger | string | `null` | no
title | The title for the callout | string | `null` | no
title-class | Classes for the title container (to customize the title) | string | `null` | no

Any other attribute you define will be directly inserted into the underlying `div.callout` element. You can, for example, define a `class`, `onclick`, `id` or any other attribute you may need. Some examples:

```blade
{{-- Minimal --}}
<x-adminlte-callout>Minimal example</x-adminlte-callout>

{{-- themes --}}
<x-adminlte-callout theme="info" title="Information">
    Info theme callout!
</x-adminlte-callout>
<x-adminlte-callout theme="success" title="Success">
    Success theme callout!
</x-adminlte-callout>
<x-adminlte-callout theme="warning" title="Warning">
    Warning theme callout!
</x-adminlte-callout>
<x-adminlte-callout theme="danger" title="Danger">
    Danger theme callout!
</x-adminlte-callout>

{{-- Custom --}}
<x-adminlte-callout theme="success" class="bg-teal" icon="fas fa-lg fa-thumbs-up" title="Done">
    <i class="text-dark">Your payment was complete!</i>
</x-adminlte-callout>
<x-adminlte-callout theme="danger" title-class="text-danger text-uppercase"
    icon="fas fa-lg fa-exclamation-circle" title="Payment Error">
    <i>There was an error on the payment procedure!</i>
</x-adminlte-callout>
<x-adminlte-callout theme="info" class="bg-gradient-info" title-class="text-bold text-dark"
    icon="fas fa-lg fa-bell text-dark" title="Notification">
    This is a notification.
</x-adminlte-callout>
<x-adminlte-callout theme="danger" class="bg-gradient-pink" title-class="text-uppercase"
    icon="fas fa-lg fa-leaf text-purple" title="observation">
    <i>A styled observation for the user.</i>
</x-adminlte-callout>
```

![Callout Component](https://user-images.githubusercontent.com/63609705/98481652-71288480-21da-11eb-87e4-7562f9eb8f0e.png)

### Card

Represents an `AdminLTE` card box. The following attributes are available:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
collapsible | Enables a collapsible card with a button to collapse/expand it. Use the `'collapsed'` string value to initiate the card on collapsed mode | any | `null` | no
disabled | Disables the card (an overay will show over the card) | any | `null` | no
icon | A `fontawesome` icon for the card header | string | `null` | no
maximizable | Enables a maximizable card with a button to maximize it | any | `null` | no
removable | Enables a removable card with a button to remove it | any | `null` | no
theme | The card theme: light, dark, primary, secondary, info, success, warning, danger or any other `AdminLTE` color like lighblue or teal | string | `null` | no
theme-mode | The theme mode (`full` or `outline`) | string | `null` | no
title | The title for the card header | string | `null` | no

Any other attribute you define will be directly inserted into the underlying `div.card` element. You can, for example, define extra classes using `class`, or use `onclick`, `id` or any other attribute you may need. Some examples:

```blade
{{-- Minimal with a title --}}
<x-adminlte-card title="Card"/>

{{-- Disabled --}}
<x-adminlte-card title="Disabled Card" theme="teal" disabled>
    A disabled card with teal theme...
</x-adminlte-card>

{{-- Themes --}}
<x-adminlte-card title="Dark Card" theme="dark" icon="fas fa-lg fa-moon">
    A dark theme card...
</x-adminlte-card>
<x-adminlte-card title="Lightblue Card" theme="lightblue" theme-mode="outline"
    icon="fas fa-lg fa-envelope" removable>
    A removable card with outline lightblue theme...
</x-adminlte-card>
<x-adminlte-card title="Purple Card" theme="purple" icon="fas fa-lg fa-fan" removable collapsible>
    A removable and collapsible card with purple theme...
</x-adminlte-card>
<x-adminlte-card title="Success Card" theme="success" theme-mode="full" icon="fas fa-lg fa-thumbs-up"
    collapsible="collapsed">
    A collapsible card with full success theme and collapsed...
</x-adminlte-card>
<x-adminlte-card title="Info Card" theme="info" icon="fas fa-lg fa-bell" collapsible removable maximizable>
    An info theme card with all the tool buttons...
</x-adminlte-card>
<x-adminlte-card title="Info Card" theme="maroon" theme-mode="full" icon="fas fa-lg fa-bell"
    collapsible removable maximizable>
    <x-adminlte-input name="User" placeholder="Username"/>
    <x-adminlte-input name="Pass" type="password" placeholder="Password"/>
    <x-adminlte-button class="d-flex ml-auto" theme="light" label="submit" icon="fas fa-sign-in"/>
</x-adminlte-card>
```

> **NOTE:** On the examples all the cards where wrapped inside a `<div class="col-md-3"></div>` element.

![Card Component](https://user-images.githubusercontent.com/63609705/99713522-2f71c680-2a83-11eb-8596-91a2f15146f1.png)

### Info Box

Represents an `AdminLTE` info box widget. The following attributes are available:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
icon | A Font Awesome icon for the info box | string | `null` | no
icon-theme | The icon wrapper theme (same values as `theme` property) | string | `null` | no
description | A long text/description for the info box | string | `null` | no
progress | Enables a progress bar for the box. The value should be an integer with the percentage of the progress bar | int | `null` | no
progress-theme | The progress bar theme (same values as `theme` property) | string | `null` | no
text | A short text/description for the info box | string | `null` | no
theme | The small box theme: light, dark, primary, secondary, info, success, warning, danger or any other AdminLTE color like lighblue or teal | string | `null` | no
title | A title/header for the info box | string | `null` | no

Any other attribute you define will be directly inserted into the underlying `div.info-box` element. So, for example, you can define extra classes using the `class` attribute, use the `onclick`, the `id` or any other attribute you may need.

This component also provides the next `Javascript` utility method:

- **`_adminlte_ibUtils.update(target, data)`**: To update the data of the **target** info box element. The **target** should be an `id` attribute of a `div.info-box` element. The **data** should be an object with the new attributes, the supported object keys are: `title`, `text`, `description`, `icon` and `progress` (see examples for more details).

Some examples:

```blade
{{-- Minimal with title, text and icon --}}
<x-adminlte-info-box title="Title" text="some text" icon="far fa-lg fa-star"/>

{{-- Themes --}}
<x-adminlte-info-box title="Views" text="424" icon="fas fa-lg fa-eye text-dark" theme="gradient-teal"/>

<x-adminlte-info-box title="Downloads" text="1205" icon="fas fa-lg fa-download" icon-theme="purple"/>

<x-adminlte-info-box title="528" text="User Registrations" icon="fas fa-lg fa-user-plus text-primary"
    theme="gradient-primary" icon-theme="white"/>

<x-adminlte-info-box title="Tasks" text="75/100" icon="fas fa-lg fa-tasks text-orange" theme="warning"
    icon-theme="dark" progress=75 progress-theme="dark"
    description="75% of the tasks have been completed"/>

{{-- Updatable --}}
<x-adminlte-info-box title="Reputation" text="0/1000" icon="fas fa-lg fa-medal text-dark"
    theme="danger" id="ibUpdatable" progress=0 progress-theme="teal"
    description="0% reputation completed to reach next level"/>

@push('js')
<script>

    $(document).ready(function() {

        let updateIBox = () =>
        {
            // Update data.
            let rep = Math.floor(1000 * Math.random());
            let idx = rep < 100 ? 0 : (rep > 500 ? 2 : 1);
            let progress = Math.round(rep * 100 / 1000);
            let text = rep + '/1000';
            let icon = 'fas fa-lg fa-medal ' + ['text-primary', 'text-light', 'text-warning'][idx];
            let description = progress + '% reputation completed to reach next level';

            let data = {text, icon, description, progress};
            _adminlte_ibUtils.update('ibUpdatable', data);
        };

        setInterval(updateIBox, 5000);
    })

</script>
@endpush
```

> **NOTE:** On the examples all the widgets where wrapped inside a `<div class="col-md-4"></div>` element.

![Info Box Component](https://user-images.githubusercontent.com/63609705/101254504-84f1d880-36fd-11eb-9894-6ebc16dce124.png)

### Profile col Item, Profile Row Item

Both components represents an item for the `AdminLTE` profile widget. The difference is that on the **profile-col-item** the elements are stacked vertically, while on the **profile-row-item** the element are stacked horizontally. The following attributes are available:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
badge | A badge theme for the text attribute. When used, the text attribute will be wrapped inside a badge of the configured theme. | string | `null` | no
icon | A `fontawesome` icon for the item | string | `null` | no
text | The text/description for the item | string | `null` | no
title | The title/header for the item | string | `null` | no
size | The item size. Used to wrap the item inside a `col-size` div | integer | `null` | no
url | An url for the item. When enabled the title attribute will be wrapped inside a link pointing to that url | string | `null` | no

The available themes for the badge are: light, dark, primary, secondary, info, success, warning, danger or any other `AdminLTE` color like lighblue or teal. Any other attribute you define will be directly inserted into the underlying `div.col-<size>` element. So, for example, you can define `class`, `onclick`, `id` or any other attribute you may need. For examples, check the [Profile Widget Component](#profile-widget).

### Profile Widget

Represents an `AdminLTE` profile widget. The following attributes are available:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
cover | A cover image url for the profile header section (overlays the theme) | string | `null` | no
desc | A description for the user profile | string | `null` | no
footer-class | Extra classes for the profile footer (to customize the footer section) | string | `null` | no
img | An image url for the user profile | string | `null` | no
header-class | Extra classes for the profile header (to customize the header section) | string | `null` | no
layout-type | The profile header layout type (`modern` or `classic`). | string | `'modern'` | no
name | The user name of the profile | string | `null` | no
theme | The profile header theme: light, dark, primary, secondary, info, success, warning, danger or any other `AdminLTE` color like lighblue or teal | string | `null` | no

Any other attribute you define will be directly inserted into the underlying `div.card.card-widget` element. So, for example, you can define `class`, `onclick`, `id` or any other attribute you may need. There is a main `slot` available to provide content into the footer section, usually adding [Profile Col Item or Profile Row Item](#profile-col-item-profile-row-item) elements, but you can try with custom content also.

Some examples with **modern** (default) layout:

```blade
{{-- Minimal with a name --}}
<x-adminlte-profile-widget name="User Name"/>

{{-- Themes --}}
<x-adminlte-profile-widget name="John Doe" desc="Administrator" theme="teal"
    img="https://picsum.photos/id/1/100">
    <x-adminlte-profile-col-item title="Followers" text="125" url="#"/>
    <x-adminlte-profile-col-item title="Following" text="243" url="#"/>
    <x-adminlte-profile-col-item title="Posts" text="37" url="#"/>
</x-adminlte-profile-widget>

<x-adminlte-profile-widget name="Sarah O'Donell" desc="Commercial Manager" theme="primary"
    img="https://picsum.photos/id/1011/100">
    <x-adminlte-profile-col-item class="text-primary border-right" icon="fas fa-lg fa-gift"
        title="Sales" text="25" size=6 badge="primary"/>
    <x-adminlte-profile-col-item class="text-danger" icon="fas fa-lg fa-users" title="Dependents"
        text="10" size=6 badge="danger"/>
</x-adminlte-profile-widget>

<x-adminlte-profile-widget name="Robert Gleeis" desc="Sound Manager" theme="warning"
    img="https://picsum.photos/id/304/100" header-class="text-left" footer-class="bg-gradient-dark">
    <x-adminlte-profile-col-item title="I'm also" text="Artist" size=3
        class="text-orange border-right border-warning"/>
    <x-adminlte-profile-col-item title="Loves" text="Music" size=6
        class="text-orange border-right border-warning"/>
    <x-adminlte-profile-col-item title="Like to" text="Travel" size=3
        class="text-orange"/>
</x-adminlte-profile-widget>

<x-adminlte-profile-widget name="Alice Viorich" desc="Community Manager" theme="purple"
    img="https://picsum.photos/id/454/100" footer-class="bg-gradient-pink">
    <x-adminlte-profile-col-item icon="fab fa-2x fa-instagram" text="Instagram" badge="purple" size=4/>
    <x-adminlte-profile-col-item icon="fab fa-2x fa-facebook" text="Facebook" badge="purple" size=4/>
    <x-adminlte-profile-col-item icon="fab fa-2x fa-twitter" text="Twitter" badge="purple" size=4/>
</x-adminlte-profile-widget>

{{-- Custom --}}
<x-adminlte-profile-widget class="elevation-4" name="Willian Dubling" desc="Web Developer"
    img="https://picsum.photos/id/177/100" cover="https://picsum.photos/id/541/550/200"
    header-class="text-white text-right" footer-class='bg-gradient-dark'>
    <x-adminlte-profile-row-item title="4+ years of experience with"
        class="text-center border-bottom border-secondary"/>
    <x-adminlte-profile-col-item title="Javascript" icon="fab fa-2x fa-js text-orange" size=3/>
    <x-adminlte-profile-col-item title="PHP" icon="fab fa-2x fa-php text-orange" size=3/>
    <x-adminlte-profile-col-item title="HTML5" icon="fab fa-2x fa-html5 text-orange" size=3/>
    <x-adminlte-profile-col-item title="CSS3" icon="fab fa-2x fa-css3 text-orange" size=3/>
    <x-adminlte-profile-col-item title="Angular" icon="fab fa-2x fa-angular text-orange" size=4/>
    <x-adminlte-profile-col-item title="Bootstrap" icon="fab fa-2x fa-bootstrap text-orange" size=4/>
    <x-adminlte-profile-col-item title="Laravel" icon="fab fa-2x fa-laravel text-orange" size=4/>
</x-adminlte-profile-widget>
```

> **NOTE:** On the examples all the profile widgets where wrapped inside a `<div class="col-md-4"></div>` element.

![Profile Widget Component Modern](https://user-images.githubusercontent.com/63609705/100460256-a7547800-30a5-11eb-822e-f9f27e7160b3.png)

Some examples with **classic** layout:

```blade
{{-- Layout Classic / Minimal --}}
<x-adminlte-profile-widget name="User Name" layout-type="classic"/>

{{-- Layout Classic / Theme --}}
<x-adminlte-profile-widget name="John Doe" desc="Administrator" theme="lightblue"
    img="https://picsum.photos/id/1/100" layout-type="classic">
    <x-adminlte-profile-row-item icon="fas fa-fw fa-user-friends" title="Followers" text="125"
        url="#" badge="teal"/>
    <x-adminlte-profile-row-item icon="fas fa-fw fa-user-friends fa-flip-horizontal" title="Following"
        text="243" url="#" badge="lightblue"/>
    <x-adminlte-profile-row-item icon="fas fa-fw fa-sticky-note" title="Posts" text="37"
        url="#" badge="navy"/>
</x-adminlte-profile-widget>

{{-- Layout Classic / Custom --}}
<x-adminlte-profile-widget name="Roxana Saziadko" desc="Graphic Designer" class="elevation-4"
    img="https://picsum.photos/id/1027/100" cover="https://picsum.photos/id/130/550/200"
    layout-type="classic" header-class="text-right" footer-class="bg-gradient-teal">
    <x-adminlte-profile-col-item class="border-right text-dark" icon="fas fa-lg fa-tasks"
        title="Projects Done" text="25" size=6 badge="lime"/>
    <x-adminlte-profile-col-item class="text-dark" icon="fas fa-lg fa-tasks"
        title="Projects Pending" text="5" size=6 badge="danger"/>
    <x-adminlte-profile-row-item title="Contact me on:" class="text-center text-dark border-bottom"/>
    <x-adminlte-profile-row-item icon="fab fa-fw fa-2x fa-instagram text-dark" title="Instagram"
        url="#" size=4/>
    <x-adminlte-profile-row-item icon="fab fa-fw fa-2x fa-facebook text-dark" title="Facebook"
        url="#" size=4/>
    <x-adminlte-profile-row-item icon="fab fa-fw fa-2x fa-twitter text-dark" title="Twitter"
        url="#" size=4/>
</x-adminlte-profile-widget>
```

> **NOTE:** On the examples all the profile widgets where wrapped inside a `<div class="col-md-4"></div>` element.

![Profile Widget Component Classic](https://user-images.githubusercontent.com/63609705/100460252-a4f21e00-30a5-11eb-936e-fd7382c63031.png)

### Progress

Represents an `AdminLTE` styled progress bar. The following attributes are available:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
animated | Enables animated mode on the progress | any | `null` | no
size | The progress bar size (`sm`, `xs` or `xxs`) | string | `null` | no
striped | Enables stripes on the progress bar | any | `null` | no
theme | The progress bar theme: light, dark, primary, secondary, info, success, warning, danger or any other `AdminLTE` color like lighblue or teal | string | `info` | no
value | The progress bar percentage value (integer between 0 and 100) | int | `0` | no
vertical | Enables vertical mode on the progress bar | any | `null` | no
with-label | Enables a percentage label on the progress bar | any | `null` | no

Any other attribute you define will be directly inserted into the underlying `div.progress` element. You can, for example, define a `class`, `onclick`, `id` or any other attribute you may need.

This component also provides the next `Javascript` utility methods:

- **`_adminlte_pbUtils.getValue(target)`**: To get the progress bar value of the **target** progress element. The **target** should be an `id` attribute of a `div.progress` element.

- **`_adminlte_pbUtils.setValue(target, value)`**: To update the progress bar value of the **target** progress element. The **target** should be an `id` attribute of a `div.progress` element. The **value** should be an integer.

Some examples:

```blade
{{-- Minimal --}}
<x-adminlte-progress/>

{{-- themes --}}
<x-adminlte-progress theme="light" value=55/>
<x-adminlte-progress theme="dark" value=30/>
<x-adminlte-progress theme="primary" value=95/>
<x-adminlte-progress theme="secondary" value=40/>
<x-adminlte-progress theme="info" value=85/>
<x-adminlte-progress theme="warning" value=25/>
<x-adminlte-progress theme="danger" value=50/>
<x-adminlte-progress theme="success" value=75/>

{{-- Custom --}}
<x-adminlte-progress theme="teal" value=75 animated/>
<x-adminlte-progress size="sm" theme="indigo" value=85 animated/>
<x-adminlte-progress theme="pink" value=50 animated with-label/>

{{-- Vertical --}}
<x-adminlte-progress theme="purple" value=40 vertical/>
<x-adminlte-progress theme="orange" value=80 vertical animated/>
<x-adminlte-progress theme="navy" value=70 vertical striped with-label/>
<x-adminlte-progress theme="lime" size="xxs" value=90 vertical/>

{{-- Dinamic Change --}}
<x-adminlte-progress id="pbDinamic" value="5" theme="lighblue" animated with-label/>
{{-- Update the previous progress bar every 2 seconds, incrementing by 10% each step --}}
@push('js')
<script>
    $(document).ready(function() {
        let inc = (val) => {
            let v = _adminlte_pbUtils.getValue('pbDinamic') + val;
            return v > 100 ? 0 : v;
        };
        setInterval(
            () => _adminlte_pbUtils.setValue('pbDinamic', inc(10)),
            2000
        );
    })
</script>
@endpush
```

![Progress Component](https://user-images.githubusercontent.com/63609705/99121915-1036ed00-25dc-11eb-916f-19d3e4b14c37.png)

### Small Box

Represents an `AdminLTE` small box widget. The following attributes are available:

Attribute | Description | Type | Default | Required
----------|-------------|------|---------|---------
icon | A Font Awesome icon for the small box | string | `null` | no
loading | Enables a loading animation (an overlay with a loading icon will show over the box) | any | `null` | no
text | The text/description for the small box | string | `null` | no
theme | The small box theme: light, dark, primary, secondary, info, success, warning, danger or any other AdminLTE color like lighblue or teal | string | `null` | no
title | The title/header for the small box | string | `null` | no
url | An url for the small box. When enabled, a link-styled footer section will be visible pointing to that url | string | `null` | no
url-text | A text/label associated with the footer url | string | `null` | no

Any other attribute you define will be directly inserted into the underlying `div.small-box` element. So, for example, you can define extra classes using the `class` attribute, use the `onclick`, the `id` or any other attribute you may need.

This component also provides the next `Javascript` utility methods:

- **`_adminlte_sbUtils.toggleLoading(target)`**: To toggle the loading animation of the **target** small box. The **target** should be an `id` attribute of a `div.small-box` element.

- **`_adminlte_sbUtils.update(target, data)`**: To update the data of the **target** small box element. The **target** should be an `id` attribute of a `div.small-box` element. The **data** should be an object with the new attributes, the supported object keys are: `title`, `text`, `icon` and `url` (see examples for more details).

Some examples:

```blade
{{-- Minimal with title, text and icon --}}
<x-adminlte-small-box title="Title" text="some text" icon="fas fa-star"/>

{{-- Loading --}}
<x-adminlte-small-box title="Loading" text="Loading data..." icon="fas fa-chart-bar"
    theme="info" url="#" url-text="More info" loading/>

{{-- Themes --}}
<x-adminlte-small-box title="424" text="Views" icon="fas fa-eye text-dark"
    theme="teal" url="#" url-text="View details"/>

<x-adminlte-small-box title="Downloads" text="1205" icon="fas fa-download text-white"
    theme="purple"/>

<x-adminlte-small-box title="528" text="User Registrations" icon="fas fa-user-plus text-teal"
    theme="primary" url="#" url-text="View all users"/>

{{-- Updatable --}}
<x-adminlte-small-box title="0" text="Reputation" icon="fas fa-medal text-dark"
    theme="danger" url="#" url-text="Reputation history" id="sbUpdatable"/>

@push('js')
<script>

    $(document).ready(function() {

        let updateBox = () =>
        {
            // Stop loading animation.
            _adminlte_sbUtils.toggleLoading('sbUpdatable');

            // Update all the data.
            let rep = Math.floor(1000 * Math.random());
            let idx = rep < 100 ? 0 : (rep > 500 ? 2 : 1);
            let text = 'Reputation - ' + ['Basic', 'Silver', 'Gold'][idx];
            let icon = 'fas fa-medal ' + ['text-primary', 'text-light', 'text-warning'][idx];
            let url = ['url1', 'url2', 'url3'][idx];

            let data = {text, title: rep, icon, url};
            _adminlte_sbUtils.update('sbUpdatable', data);
        };

        let startUpdateProcedure = () =>
        {
            // Simulate loading procedure.
            _adminlte_sbUtils.toggleLoading('sbUpdatable');

            // Wait and update the data.
            setTimeout(updateBox, 2000);
        };

        setInterval(startUpdateProcedure, 10000);
    })

</script>
@endpush
```

> **NOTE:** On the examples all the widgets where wrapped inside a `<div class="col-md-4"></div>` element.

![Small Box Component](https://user-images.githubusercontent.com/63609705/100786120-700d0080-33f0-11eb-9cba-d3a87d4b0212.png)