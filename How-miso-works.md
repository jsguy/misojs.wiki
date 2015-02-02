## Models, views, controllers

When creating a route, you must assign a controller and a view to it - this is achieved by creating a file in the `/mvc` directory - by convention, you should name it as per the path you want, (see the [routing section](#routing) for details).

Here is a minimal example using the sugartags, and getting a parameter:

```javascript
var m = require('mithril'),
	miso = require('../server/miso.util.js'),
	sugartags = require('../server/mithril.sugartags.node.js')(m);

module.exports.index = {
	controller: function(params) {
		this.who = miso.getParam('who', params, 'world');
		return this;
	},
	view: function(ctrl){
		with(sugartags) {
			return DIV('Hello ' + ctrl.who);
		}
	}
};
```

Save this into a file `/mvc/hello.js`, and open http://localhost/hellos, this will show "Hello world". Note the 's' on the end - this is due to how the [route by convention](#route-by-convention) works.

Now open `/cfg/routes.json`, and add the following routes:

```javascript
	"/hello": { "method": "get", "name": "hello", "action": "index" },
	"/hello/:who": { "method": "get", "name": "hello", "action": "index" }
```

Save the file, and go back to the browser, and you'll see an error! This is because we have now overridden the automatic route. Open http://localhost/hello, and you'll see our action. Now open http://localhost/hello/YOURNAME, and you'll see it getting the first parameter, and greeting you!

## Routing

The routing can be defined in one of two ways

### Route by convention

You can use a naming convention as follows:

|Action 		|Method 		|URL 						|Description|
|---------------|---------------|---------------------------|-----------|
|index 		|GET 		|[controller] + 's'			|List the items|
|edit 		|GET 		|[controller]/[id]			|Display a form to edit the item|
|delete 		|POST 		|[controller]/[id]/delete 	|Deletes an item|
|new 		|GET 		|[controller] + 's' + '/new' 			|Display a form to add a new item|

**Example**

Say you have a mvc file named "user.js", and you define an action like so:

```javascript
module.exports.index = {...
```
Miso will automatically map a "GET" to "/users".  

**Example**

Say you have a mvc file named "user.js", and you define an action like so:

```javascript
module.exports.edit = {...
```
Miso will automatically map a "GET" to "/user/:user_id", so that users are access via a route such as "/user/27" for use with ID of 27. *Note:* You can get the user_id using a miso utility: `var userId = miso.getParam('user_id', params);`.

### Route by configuration

By using `/cfg/routes.json` config file:

```javascript
{
	"[Pattern]": { "method": "[Method]", "name": "[Route name]", "action": "[Action]" }
}
``` 

Where:

* **Pattern** - the [route pattern](#routing-patterns) we want, including any parameters
* **Method** - one of 'GET', 'POST', 'PUT', 'DELETE'
* **Route** name - name of your route file from /mvc
* **Action** - name of the action to call on your route file from /mvc

**Example**

```javascript
{
	"/": { "method": "get", "name": "home", "action": "index" }
}
``` 

This will map a "GET" to the root of the URL for the `index` action in `home.js`

**Note:** The routing config will override any automatically defined routes, so if you need multiple routes to point to the same action, you must manually define them. For example, if you have a mvc file named "term.js", and you define an action like so:

**Example**

```javascript
module.exports.index = {...
```

Miso will automatically map a "GET" to "/terms". Now, if you want to map it also to "/AGB", you will need to add two entries in the routes config:

**Example**

```javascript
{
	"/terms": { "method": "get", "name": "terms", "action": "index" },
	"/AGB": { "method": "get", "name": "terms", "action": "index" }
}
``` 

This is because Miso assumes that if you override the defaulted routes, you actually want to replace them, not just override them. *Note:* this is correct behaviour, as it minority case is when you want more than one route pointing to the same action.

### Routing patterns

|Type			| Example|
|---------------|---------|
|Path 			| "/abcd" - match paths starting with /abcd|
|Path Pattern	| "/abc?d" - match paths starting with /abcd and /abd|
|Path Pattern	| "/ab+cd" - match paths starting with /abcd, /abbcd, /abbbbbcd and so on|
|Path Pattern	| "/ab*cd" - match paths starting with /abcd, /abxcd, /abFOOcd, /abbArcd and so on|
|Path Pattern	| "/a(bc)?d" - will match paths starting with /ad and /abcd|
|Regular Expression| /\/abc\|\/xyz/ - will match paths starting with /abc and /xyz|
|Array			| ["/abcd", "/xyza", /\/lmn\|\/pqr/] - match paths starting with /abcd, /xyza, /lmn, and /pqr|

### Links

When you create links, in order to get the app to work as an SPA, you must pass in m.route as a config, so that the history will be updated correctly, for example:

```javascript
A({href:"/users/new", config: m.route}, "Add new user")
```

This will correctly work as a SPA. If you leave out `config: m.route`, the app will still work, but the page will reload every time the link is followed.