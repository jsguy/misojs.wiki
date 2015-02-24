# !DRAFT! Getting started

This guide will take you through making your first miso app.

## Installation

To install miso, use npm:

```javascript
npm install misojs -g
```

To create and run a miso app in a new directory:

```javascript
miso -n myapp
cd myapp
miso run
```

You should now see something like:

```
Miso is listening at http://localhost:6476 in development mode
```

Open your browser at `http://localhost:6476` and you will see the default miso screen

## Hello world

Create a new file `hello.js` in `myapp/mvc` like so:

```javascript
var m = require('mithril'),
	miso = require('../server/miso.util.js'),
	sugartags = require('mithril.sugartags')(m);

var edit = module.exports.edit = {
	models: {
		hello: function(data){
			this.who = m.prop(data.who);
		}
	},
	controller: function(params) {
		var who = miso.getParam('hello_id', params);
		this.model = new edit.models.hello({who: who});
		return this;
	},
	view: function(ctrl) {
		with(sugartags) {
			return DIV("Hello " + ctrl.model.who());
		}
	}
};
```

Then open [http://localhost:6476/hello/YOURNAME](http://localhost:6476/hello/YOURNAME) and you should see "Hello YOURNAME".

Let us take a look at what each piece of the code is actually doing:

```javascript
var m = require('mithril'),
	miso = require('../server/miso.util.js'),
	sugartags = require('mithril.sugartags')(m);
```

Here we grab mithril, miso utilities and sugar tags - technically speaking, we really only need mithril, but the other libraries are very useful as well.

```javascript
var edit = module.exports.edit = {
	models: {
		hello: function(data){
			this.who = m.prop(data.who);
		}
	},
```

By placing our `mvc` object on `module.exports.edit`, automatic routing is applied by miso - you can read more about [how the automatic routing works here](https://github.com/jsguy/misojs/wiki/How-miso-works#route-by-convention). Placing our `hello` model on the `models` attribute of the object ensures that miso can figure out what your models are, and will create a persistence API automatically for you when the server starts up, so that you can save your models into the database.

```javascript
controller: function(params) {
	var who = miso.getParam('hello_id', params);
	this.model = new edit.models.hello({who: who});
	return this;
},
```

The controller uses `miso.getParam` to retreive the parameter - this is so that it can work seamlessly on both the server and client side. We create a new model, and very importantly `return this` ensures that miso can get access to the controller correctly.

```javascript
view: function(ctrl) {
	with(sugartags) {
		return DIV("Hello " + ctrl.model.who());
	}
}
```

The view uses `sugartags` to render the DIV tag - this is strictly not required, but I find that people tend to understand the sugartags syntax better than pure mithril, as it looks a little more like HTML, though of course you could use standard mithril syntax if you prefer.

You now have a complete hello world app!

## Todo

Hello world is an exciting app, but wait till you see what the todo app can do!

Start by creating a new app, with the "todo" skeleton. (not inside the `myapp` directory!)

```javascript
miso -n todoapp -s todo
cd todoapp
miso run
```

In `/mvc` you'll see a file `todo.js`, open it.
We will now look at some of the new features introduced in the todo app. The first thing you'll notice is that it has the same structure as the hello world app - except we are exporting to `index` instead of `edit`. This is because this app is using the [single url pattern](https://github.com/jsguy/misojs/wiki/Patterns#single-url-mvc), which means it handles all actions autonomously, plus looks a lot like a normal mithril app.

```javascript
bindings = require('../server/mithril.bindings.node.js')(m),
api = require('../system/api.server.js')(m, this);
```

We use all the same libraries, plus the [mithril.bindings](https://github.com/jsguy/mithril.bindings) bi-directional binding library and the miso `server api`.

```javascript
models: {
	//	Our todo model
	todo: function(data){
		data.done = data.done == "false"? false: data.done;
		this.text = data.text;
		this.done = m.p(data.done);
		this._id = data._id;
	}
},
```

In the model, we ensure that we handle ajax requests "false" values, in the line that reads `data.done = data.done == "false"? false: data.done;` - this is due to how ajax works - values are always strings.

```javascript
ctrl.addTodo = function(e){
	...
		api.save({ type: 'todo.index.todo', model: newTodo } ).then(function(res){
			newTodo._id = res.result;
		});
	...
};
```

Here we use the API to save a model - you'll notice that you need to pass in the type - this is so that we can use arbitrary javascript objects as models, (which is what a mithril model is), yet have the API identify and validate/save the model.
The request returns a promise, so you must call `.then` on it, to get the result. When saving a new model, it is recommended to set the ID on it, so that if you need to do anything else with the model later, eg: update or delete it.

All API calls return a promise, so the general API pattern is:

```javascript
api.ACTION({ type: 'TYPE', ... options ... }).then(CALLBACK);
```

Depending on what action you're calling, there will be different options available, for example to delete you only need the type and id.

