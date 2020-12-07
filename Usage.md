## Default Layout

Default layout is the one authenticated users should see. Using the default layout is easy. You can use the following template:

```
@extends('uikit::page')

@section('title', 'Dashboard')

@section('navbar_links')
    {{-- Additional links on right side of the navbar --}}
@stop

@stop

@section('content')
    {{-- Page contents goes here --}}
@stop

@section('footer_content')
    {{-- Footer content goes here --}}
@stop

@section('css')
    <link rel="stylesheet" href="{{ mix('css/custom.css') }}"
    
    <style>
        .custom {
            color: #dadada;
        }
    </style>
@stop

@section('js')
    <script src="{{ mix('js/custom.js') }}"></script>
    
    <script>
        console.log('Hello, world!');
    </script>
@stop
```

You can create a new page and put some repeated sections like `navbar_links`, `footer_content` there. It should extend `uikit::page` while rest of your blade files should extend this custom page. In your other pages you can put your page contents, custom JavaScript and styles in their respective sections.

<hr>

## Auth Layout

For creating additional auth pages, you should extend `uikit::auth.auth-main` layout. Here's an example layout:

```
@extends('uikit::auth.auth-main')

@section('title', 'Confirm Email')

@section('auth_content')
    {{-- Content goes here --}}
@stop

@section('css')
    {{-- Custom style goes here --}}
@stop

@section('js')
    {{-- Custom script goes here --}}
@stop
```
