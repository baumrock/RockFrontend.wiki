RockFrontend provides a PHP-only postCSS feature. That means you need no additional software, no build tools, just activate the postCSS feature in the module settings and start using these features right away:

* write PX values in LESS/CSS, get REM units for your browser
* use the awesome GROW feature for fluid font sizes (and paddings, margins, etc)

# PXREM

Will turn this:

```css
p { font-size: 10pxrem; }
```

Into that:

```css
p { font-size: 0.625rem } /* 10px */
```

# Fluid font sizes

Fluid sizes are as simple to use as this:

```css
h1 { font-size: rfGrow(20pxrem, 50pxrem); }
```

This means that your h1 will have 20px on screens that are `375px` or less and it will have 50px on screens that are `1440px` wide or more. In between it will scale linearly, so at a screen of 532.5 (middle of 375 and 1440) you'll have a 35px sized h1.

## Custom min/max values

You can set custom min/max values either globally for your project of even directly in your rfGrow() call:

```php
// add this to site/config.php
$config->growMin = 600;
$config->growMax = 1000;
```

Now in the example above your h1 would be 20px@600- and 50px@1000+ and linearly fluid in between 😎

But that not enough you can also use custom min/max values, which is helpful if you have designs that are totally different above or below a specific breakpoint. For example you have two columns side by side on desktop and one column below the other one on mobile. Maybe you want to adjust paddings or margins only for the desktop version, but make the h2 grow all the way up from mobile to desktop? Easy. See the example (for demonstration here we use LESS, but it does also work in CSS):

```less
// grow h2 from mobile to desktop
h2 { font-size: rfGrow(15pxrem, 30pxrem); }

// grow side padding only on medium screens and above
@media(min-width: @breakpoint-m) {
  // here we tell it to use a MIN setting of @breakpoint-m
  // @breakpoint-m is a UIkit LESS variable, eg 960px
  .tm-text { padding-right: rfGrow(20pxrem, 50pxrem, @breakpoint-m); }
}
```

That means we get 20px padding @breakpoint-m and 50px padding @ 1440 (which is the default maximum).

![ezgif com-gif-maker](https://user-images.githubusercontent.com/8488586/200282358-24c1c387-3900-496b-864b-c60a9ade64c6.gif)

If you wanted to also define a custom max value you'd do this:

```css
.tm-text { padding-right: rfGrow(20pxrem, 50pxrem, 600, 800); }
```

Now your padding would grow from 20px@600 up to 50px@800.
