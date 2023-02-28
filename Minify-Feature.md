RockFrontend can minify your assets for you (CSS and JS). There are two ways it can do that:

* You can specify `->minify(true)` on your styles() or scripts() array (recommended!)
* You can enable the auto-minify-feature in the module settings and provide a filename that ends with `.min.css` or `.min.js`

Also see the great tutorial by Stefan about how to use this feature here: https://processwire.com/talk/topic/28224-rockfrontend-wiki-the-new-minify-feature-and-how-to-handle-asset-loading/#comment-230988

Uses [matthiasmullie/minify](https://github.com/matthiasmullie/minify)

# Enabling minify() via method call

```php
$rockfrontend->styles()
  ->add('/path/to/foo.less')
  ->add('/path/to/bar.less') // will get parsed to head.css
  ->add('/path/to/file.css')
  ->minify(true);
```

This will add `head.min.css` and `file.min.css` to your site's `<head>`.

You can also minify your assets only if `debug` is disabled (for production): `->minify(!$config->debug)`

Note: This first option does work even if you have the auto-minify checkbox in the module's settings disabled!

# Using the auto-minify-feature

If you enable the auto-minify feature RockFrontend can automatically create and load minified versions of your assets. To use the minify feature simply add `.min` to your asset path:

```php
$rockfrontend->styles()
  ->add("/path/to/your/file.min.css");
```

RockFrontend will then check if `file.css` exists. If so it will check if `file.css` is newer than `file.min.css` and if that is also the case then it will recreate the minified file.

The same applies to `scripts()->add("/path/to/file.min.js")`