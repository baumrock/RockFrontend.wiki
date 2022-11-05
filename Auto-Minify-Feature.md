If you enable the auto-minify feature RockFrontend can automatically create and load minified versions of your assets. It does not do it 100% automatically to let you have control over what you which assets you want to minify and which not.

To use the minify feature simply add `.min` to your asset path:

```php
$rockfrontend->styles()->add("/path/to/your/file.min.css");
```

RockFrontend will then check if `file.css` exists. If so it will check if `file.css` is newer than `file.min.css` and if that is also the case then it will recreate the minified file using [matthiasmullie/minify](https://github.com/matthiasmullie/minify).

The same applies to `scripts()->add("/path/to/file.min.js")`