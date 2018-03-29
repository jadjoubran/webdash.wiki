## Setup

The name of your package should start with `webdash-`. For example, `webdash-npm-scripts`, or `webdash-pwa-manifest`.

For this tutorial, I'm going to assume the plugin is called my-plugin, so we'll need to create a folder called `webdash-my-plugin`

```bash
npm install -g polymer-cli bower
mkdir webdash-my-plugin
cd $_
polymer init polymer-2-element
# Use the automatically generated package name
# Enter a description
```

Create a `.gitignore` file and add the below in it:

```
node_modules/
bower_components/
```

## Front-end

* Open the newly generated project in your favorite editor
* Open `webdash-my-plugin.html` and replace the existing import with the one below:

```html
<!-- replace this -->
<link rel="import" href="../polymer/polymer-element.html">
<!-- with this one -->
<link rel="import" href="/bower_components/polymer/polymer-element.html">
```

Write your front-end logic as a Polymer 2 Web Component!
You can take inspiration from [webdash-npm-script's front-end](https://github.com/jadjoubran/webdash-npm-scripts/blob/master/webdash-npm-scripts.html)

If you decided to use ready made Web Components from [webcomponents.org](https://webcomponents.org), make sure to always start your path with `/bower_components/..`. For example: `<link rel="import" href="/bower_components/paper-button/paper-button.html">`

## Back-end
* Create an empty `api.js` at the root folder and paste the below inside of it:

```javascript
module.exports = {
  routes: {
    get: {
      'your-endpoint-name-here': (req, res) => {
        const appRoot = req.app.locals.appRoot;//get app root pointing to the end-user's app
        const config = req.app.locals.config;//get webdash config

        const result = 40 + 2;
        return res.send({ result: 42 });
      }
    }
  }
}
```

Here's an example that creates a `GET your-endpoint-name-here` that's only accessible for your plugin.
You can also create **post**, **put** and **delete** endpoints as well.

Checkout [webdash-pwa-manifest](https://github.com/jadjoubran/webdash-pwa-manifest/blob/master/api.js) for inspiration.


## Using the Back-end

Connecting the front-end to the back-end is easy. You simply have to create a new instance of `Backend` and pass to it the name of your component (or simply access the `static get is()` as shown below).

```javascript
ready() {
  super.ready();
  this.backend = new Backend(WebdashMyPlugin.is);//replace WebdashMyPlugin with your Web Component class.
}
```

and then you can query your API by simply running:
```javascript
this.backend.get('scripts').then(data => {
    console.log(data);
})
.catch(error => {
    console.log('there was an error', error);
});
```

You also have access to `.post`, `.put` & `.delete` which work similarly. Checkout [webdash-npm-scripts](https://github.com/jadjoubran/webdash-npm-scripts/blob/master/webdash-npm-scripts.html) for inspiration.

## Package setup

Webdash plugins are node modules published to npm. Create your `package.json` by running

```bash
npm init
```
It is important to use the same package name that we've used along the way (e.g.: `webdash-my-package`).

As a temporary workaround (until Polymer 3 is released), you need to set the `"files"` options in your `package.json` to:

```
"files": [
    "bower_components/",
    "*.js",
    "*.html",
    "*.md",
    "*.json"
],
```

Checkout [webdash-package-json](https://github.com/jadjoubran/webdash-package-json/blob/master/package.json#L12) for inspiration.
This allows end users to run webdash & its plugins without the need to install `bower` on their machine.

## Test
In order to test your plugin inside webdash, follow these steps:
1. Inside your webdash plugin, run `npm link`
2. Install the latest version of webdash inside a new folder (outside of your project)
3. Inside the webdash project (not the plugin), run `npm link webdash-my-plugin` which will now create a symlink to your plugin. Any change that you make in your plugin will be directly reflected in your webdash folder.
4. Notify webdash about your plugin by manually editing your `package.json` and adding `"webdash-my-plugin": "*"` to the devDependencies.

## Design guidelines

If you plan on submitting your plugin to be verified & listed on webdash.xyz, please make sure to follow the below design guidelines:

- Only use colors defined on the `:root` element of the webdash application. You can see them here: https://github.com/jadjoubran/webdash/blob/master/index.html
- You can access these colors from JavaScript, for example:

```javascript
this.accent = getComputedStyle(this).getPropertyValue('--accent');
```

[Code to go answer: How to get CSS custom property in JavaScript](https://codetogo.io/how-to-get-css-custom-property-in-javascript/)

## Release

`npm version patch` or `npm version minor` or `npm version major`
and then `npm publish`.

## Done!
- [Submit your plugin](https://github.com/jadjoubran/webdash/wiki/Apply-for-a-verified-plugin) to be listed on the official plugins list.
- Create a new issue if you need help!