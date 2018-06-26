# Assets

Use the Asset Manager `Assets` if you want to embed certain assets like stylesheets or scripts for specific pages that you don't want to embed globally into the template.

Where you store your assets is up to you. Pager doesn't enforce a specific project structure.

Assets always belong to a certain **section**. Use sections to control where your assets are embedded. There are no predefined sections. If you don't specify a section when you `add()` an asset it will default to `head`. It is good practice to support `head` and `foot` sections in your template.

## Examples

A good place to use the `add()` method is in a specific page or `_defaults.php` file, for example.

```php
// Add "/theme/css/additional.css" to "head" section
Assets::add('<link rel="stylesheet" href="/theme/css/additional.css">');

// Add "specific.js" to "foot" section
Assets::add('<script type="text/javascript" src="specific.js"></script>', 'foot');
```

Use the `get()` method in your template (or wherever you want to embed scripts):

```html
<head>
    ...
    <!-- Assets in "head" section -->
    <?php echo Assets::get('head'); ?>
</head>
<body>
    ...
    <!-- Assets in "foot" section -->
    <?php echo Assets::get('foot'); ?>
</body>
```

# Config

The Config Manager `Config` is used to store and read system configurations. You can either `get()` or `set()` configurations.

## Examples

```php
// Set "example_config_1" to true
Config::set('example_config_1', true);

// You can also set multiple configurations at once
Config::set([
    'example_config_2' => 'something',
    'example_config_3' => 123
]);
```

The `get()` method returns the previously `set()` configurations:

```php
// Get "example_config_1"
Config::get('example_config_1'); // true

// Get "example_config_2" and "example_config_3"
Config::get('example_config_2'); // "something"
Config::get('example_config_3'); // 123
```

## Pager configurations

Pager currently uses the following configurations. These are made in the main config file `/system/config.php`.

Name | Type | Default | Description
--- | --- | --- | ---
`base_path` | string | Relative location of `index.php` | Base path for URLs
`default_localization` | string | `en` | Language tag in [RFC 5646 format](https://gist.github.com/msikma/8912e62ed866778ff8cd) (must exists as a directory in `pages`)
`default_localization_redirect` | bool | `false` | Enforce use of language subdirectory in URL (e.g. `/en/`) with automatic redirect even if it's the default language

You are encouraged to use the Config Manager for your own extensions.

# Content

The Content Manager `Content` is responsible for page content.

The page file will always be parsed **before** the template. This enables you to add assets and configurations and even change or disable the template from inside a page file. The output of the page file will be caught in a buffer and can be retrieved by using the `get()` method.

## Examples

```php
// Overrides the page file that will be included (has to be called before Content::get() to take effect)
Content::set('pages/en/something-else.php');

// Returns the output of the page file
Content::get(); // E.g. "<main><h1>Hello World!</h1></main>"

// Get the page file based on the request and the localization
Content::file(); // E.g. "pages/en/index.php"
```

# Localization

The Localization Manager `Localization` handles languages and regions. It's job is mainly to negotiate the best content language based on the `Accept-Language` request HTTP header sent by the browser and the available localizations of your website.

The `Accept-Language` header usually contains something like `de-DE, de;q=0.9, en;q=0.8`. This represents the user's preferred content language. This user, for example, wants content to be German (Germany), any German or any English in this order.

## Supporting multiple languages

To support different languages on your website you need to create according subdirectories in your `/content/pages` directory.
Name these according to [RFC 5646](https://gist.github.com/msikma/8912e62ed866778ff8cd) (e.g. `de` for German or `en-GB` for British English). You can (but don't have to) specify a region to provide different content based on a user's region. The Localization manager will negotiate the best fitting localization. If nothing can be found, it will use the default localization set in the configuration. If your default language is not English you should consider to offer a way so that the user can manually select the best fitting localization in this case.

## Examples

```php
// Get (or negotiate if not set) localization in RFC 5646 format
Localization::get(); // E.g. "en-GB"

// Get (or negotiate if not set) language code
Localization::get_language(); // E.g. "en"

// Get (or negotiate if not set) region code
Localization::get_region(); // E.g. "GB"

// Check if current localization is same as default (to get default localization use Config::get('default_localization'))
Localization::is_default(); // E.g. true

// Lists all available localizations (i.e. directories in /content/pages)
Localization::get_supported(); // E.g. ["en-GB", "en-US", "de"]

// Overrides current localization (i.e. manually changes the language and/or region)
Localization::override('de');
```

# Meta

The Meta Manager `Meta` is used to store and read meta information. You can either `get()` or `set()` meta data. There are no predefined meta keys. You are free to name them however you want.

## Examples

```php
// Set website_title to "My new website"
Meta::set('website_title', 'My new website');

// You can also set multiple meta data at once
Meta::set([
    'title' => 'New page',
    'favicon' => Config::get('base_path').'/favicon.png',
    'robots' => 'index,follow',
    'description' => 'This is a new website built with Pager.'
]);
```

The `get()` method returns the previously `set()` meta information. Use it in your template:

```html
<head>
    <!-- Title -->
    <title><?php echo Meta::get('website_title'); ?> | <?php echo Meta::get('title'); ?></title>

    <!-- Other meta data -->
    <link href="<?php echo Meta::get('favicon'); ?>" rel="icon" type="image/png">
    <meta name="robots" content="<?php echo Meta::get('robots'); ?>">
    <meta name="description" content="<?php echo Meta::get('description'); ?>">
</head>
```

# Request

The Request Manager `Request` parses the users request URI. It also force-overrides the localization if the first subdirectory of the request is a supported localization (`https://domain.tld/en/some/request` forces English localization if supported). The request will always be without the localization subdirectory.

If the request ends with a slash like `https://domain.tld/some/request/` the request automatically becomes `some/request/index`. Otherwise it would be `some/request`. This behaviour enables the distinction of physical pages from subdirectories with the same name (`/request/` gets directory, `/request` gets page).

If a page is requested but only a accordingly named directory exists it becomes the directory (and vice versa). That means that `https://domain.tld/some/request` becomes `some/request/index` if only a directory named `request` exists but not a page.

## Examples

```php
// Get the current request as an array and override localization if appropriate
Request::get(); // E.g. ["index"], ["some-page"], ["sub", "some-page"], ["sub", "some-dir", "index"], etc.

// Calls Request::get() an concatenates result with slashes
Request::get_string(); // E.g. "index", "some-page", "sub/some-page", "sub/some-dir/index", etc.
```

# Sitemap

Work in progress.

# Template

The Template Manager `Template` is responsible for creating templates. A template is part of a theme and controls the arrangement of different template parts. You can have multiple templates available but only use one at a time. Templates live iside the `/themes` directory and can be named, pre- or suffixed however you want.

The `build()` method is also the entry point to the framework and is called in the main `index.php` file.

## Examples

```php
// Includes all relevant _defaults.php files and the template file
Template::build();

// Sets a template to "default"
Template::set('default');

// Checks if a template is set
Template::is_set(); //E.g. true

// Gets the current template name
Template::get(); //E.g. "default"

// Returns the current template file or null if no template is set
Template::file(); //E.g. "theme/default.php"

// Includes a template part
Template::part('header'); //Includes "theme/header.php"

// You can also use directory structures in names
Template::set('sub/template'); //Sets template to "theme/sub/template.php"
Template::part('sub/part'); //Includes "theme/sub/part.php"
```