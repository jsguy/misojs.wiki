You can use misojs to create a [cordova app](https://cordova.apache.org/#getstarted).
The idea layout is to setup a new cordova app, then in the `www` directory create a miso app:

```bash
miso -n misoapp
```

Then edit mispapp/server.json and set:

```javascript
"cordova": true
```

Next modify the cordova app's index.html to include miso, here is an example:

```html
<!DOCTYPE html>
<html>
    <head>
        <!-- TODO: Set the security policy to allow access to your miso app - this is just an example -->
        <meta http-equiv="Content-Security-Policy" content="script-src 'self' http://127.0.0.1; object-src 'self' http://127.0.0.1">
        <meta name="format-detection" content="telephone=no">
        <meta name="msapplication-tap-highlight" content="no">
        <meta name="viewport" content="user-scalable=no, initial-scale=1, maximum-scale=1, minimum-scale=1, width=device-width">
        <link rel="stylesheet" type="text/css" href="css/index.css">
        <title>Misojs cordova example</title>
    </head>
    <body>
        <!-- Adding this allows miso to attach -->
        <section id="misoAttachmentNode"></section>
        <script type="text/javascript" src="cordova.js"></script>
        <!-- Use our cordova enabled miso app -->
        <script type="text/javascript" src="misoapp/public/miso.js"></script>
    </body>
</html>

```

TODO:

1. Run the app to generate the miso.js

2. compile

```bash
mv ./www/misoapp/node_modules/ ./tmp/www_node_modules
cordova compile android
mv ./tmp/www_node_modules/ ./www/misoapp/node_modules
```

3. Deploy


4. Run the app - modify the server config to not server cordova
