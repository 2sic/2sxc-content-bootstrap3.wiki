
## Understanding JS/CSS Dependency Handling 
To make installation quick and simple, the default package includes a CSS file to style everything which is not defined by default in Bootstrap 3. And it also has a bit of JS to decrypt e-mail addresses etc.

Assuming that you have DNN bundling/minification turned on (you should) then DNN will automatically take these files together into one, zip them, and then cache the bundle on the server. The browser will get this exact bundle. 

There's a downside though: DNN provides the _exact_ combination of CSS and JS that each page wants, meaning that if every page has a file more or less, the bundle will change every time, meaning that the browser still performs a full request against the server for almost every page visited. Not sexy.

So our goal is to ensure that on most pages, the combination of CSS/JS is _identical_, even if it means loading a bit of CSS which you don't need or some JS which is only used on some pages.   

## Optimizing the Minified CSS for All Pages
To make these templates work correctly, each file has a `<link>` line pointing to this and DNN will also correctly only include this once on every page. This is the reliable way to ensure that these templates will automatically work on every installation. 

We from [2sic](http://www.2sic.com) _also_ add the same `<link>` tag to the skin/theme, so that all pages will have the identicaly bundle of CSS. You don't have to remove them from the content-templates, as DNN will realize that this was already included, and not include it twice. These CSS are linked from the templates:

1. `dist/styles.css` - used in all content-templates

Note that you don't need the bootstrap-glyphicons.css in your pages, it's only used by the edit-dialog to provide the icon-picker. 

## Optimizing of Minified JS
For the same reason there are some script tags in the templates. We from [2sic](http://www.2sic.com) _also_ add these script tags to the skin/theme. You don't have to remove them from the content-templates, as DNN will realize that this was already included, and not include it twice. These are the JS files we provide:

1. `dist/scripts.js` - used in almost all templates for e-mail decryption and to enable the image-lightbox
1. `dist/jquery.syncHeightResponsive.min` - used to adjust the heights of boxes which are in the same row, and used in many templates
1. `dist/google-map.js` - used in all map templates