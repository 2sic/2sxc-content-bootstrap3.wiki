# Google Maps API Key Instructions

This _Content_ package include a few templates which show Google Maps. Since 2016, [Google requires all new domains using maps to first get a key](https://googlegeodevelopers.blogspot.ch/2016/06/building-for-scale-updates-to-google.html). Because of this, the included maps include a demo-key which works, but you shouldn't use it in production. 

## How To Replace the Key

First of all, you must get an API key for your site. This is annoying, but there is no real way around it. Here are [Googles instructions for getting a key](https://developers.google.com/maps/documentation/javascript/get-api-key). 

Then, you must replace the test-key in the included JavaScript file with your key. 

Open the `[your portal root]/2sxc/Content/dist/...`, the file begins with this code:

```javascript
code
```

Replace your key in here, as shown. 

```javascript
code
```

That`s it!

## Consequences of _not_ replacing the key
You may be tempted to just disable the warning we added to the JS, so that the warning is gone and the map still works. This will work for a short time, but will fail soon afterwards, when your site is live. The reason is that if a few people start doing this, then the key we included will have 