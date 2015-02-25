# !DRAFT! Creating a todo app

In this article we will create a fully functional todo app, complete with details of how to use the database API and persisting/loading your data. We recommend you first read the [Getting started] article, and understand the miso fundamentals such as where to place models and how to creating a miso controller. Please do that first, it only takes 2 minutes.


## Todo app

We will now create a new app using the [single url pattern](https://github.com/jsguy/misojs/wiki/Patterns#single-url-mvc), which means it handles all actions autonomously, plus looks a lot like a normal mithril app.

In `/mvc` save a new file as `todo.js` with the following content: 

```javascript
var m = require('mithril');

var self = module.exports.index = {
	models: {},
	controller: function(params) {
		return this;
	},
	view: function(ctrl) {
		return "TODO";
	}
};
```

Now open: [http://localhost:6476/todos](http://localhost:6476/todos) and you'll see the word "TODO". You'll notice that the url is "/todos" with an 's' on the end - as we are using [route by convention](https://github.com/jsguy/misojs/wiki/How-miso-works#route-by-convention) to map our route.

Next let's create the model for our todos - change the `models` attribute to the following:

```javascript
models: {
	//	Our todo model
	todo: function(data){
		this.text = data.text;
		this.done = m.p(data.done == "false"? false: data.done);
		this._id = data._id;
	}
},
```

Each line in the model does the following:

* `this.text` - The text that is shown on the todo
* `this.data` - This represents if the todo has been completed - we ensure that we handle the "false" values correctly, as ajax responses are always strings.
* `this._id` - The key for the todo - you must use `_id` for this

The model can now be used to store and retreive todos - miso automatically picks up any objects on the `models` attribute of your mvc file, and maps it in the API. We will soon see how that works. Next add the following code as the controller:

```javascript
controller: function(params) {
	var myTodos = [{text: "Learn miso"}, {text: "Build miso app"}];
	this.list = Object.keys(myTodos).map(function(key) {
		return new self.models.todo(myTodos[key]);
	});
	return this;
},
```

This does the following:

* Creates `myTodos` which is a list of objects that represents todos
* `this.list` - creates a list of todo model objects by using `new self.models.todo(...` on each myTodos object.
* `return this` must be done in all controllers, it makes sure that miso can correctly get access to the controller object.

Now update the view like so:

```javascript
view: function(ctrl) {
	return m("UL", [
		ctrl.list.map(function(todo){
			return m("LI", todo.text)
		})
	]);
}
```

This will iterate on your newly created list of todo model objects and display the on screen. Your complete program should look like this:

```javascript
var m = require('mithril');

var self = module.exports.index = {
	models: {
		//	Our todo model
		todo: function(data){
			this.text = data.text;
			this.done = m.p(data.done == "false"? false: data.done);
			this._id = data._id;
		}
	},
	controller: function(params) {
		var myTodos = [{text: "Learn miso"}, {text: "Build miso app"}];
		this.list = Object.keys(myTodos).map(function(key) {
			return new self.models.todo(myTodos[key]);
		});
		return this;
	},
	view: function(ctrl) {
		return m("UL", [
			ctrl.list.map(function(todo){
				return m("LI", todo.text)
			})
		]);
	}
};
```

<blockquote>
So far we have only used pure mithril to create our app - miso did do some of the grunt-work behind the scenes, but we can do much more.
</blockquote>


Let us add some useful libraries, change the top section to:

```javascript
var m = require('mithril'),
	sugartags = require('mithril.sugartags')(m),
	bindings = require('../server/mithril.bindings.node.js')(m),
	miso = require('../server/miso.util.js'),
	api = require('../system/api.server.js')(m, this);
```

This will include the following libraries:

* [mithril.sugartags](https://github.com/jsguy/mithril.sugartags) - allows rendering HTML using tags that look a little more like HTML than standard mithril
* [mithril.bindings](https://github.com/jsguy/mithril.bindings) Bi-directional data bindings for richer models
* miso utilities - isomorphic abstraction for common tasks
* api - the configured database adaptor

Let us start with the sugar tags, update the view to read:

```javascript
view: function(ctrl) {
	with(sugartags) {
		return UL([
			ctrl.list.map(function(todo){
				return LI(todo.text)
			})
		])
	};
}
```

So using sugartags allows us to write more concise views, that look more like natural HTML.

Next let us update the functionality a little - add the following method to the controller:

```javascript
this.done = function(todo){
	return function() {
		todo.done(!todo.done());
	}
};
```

This method will return a function that toggles the `done` attribute on the passed in todo. Next change the view to:

```javascript
view: function(ctrl) {
	with(sugartags) {
		return [
			STYLE(".done{text-decoration: line-through;}"),
			UL([
				ctrl.list.map(function(todo){
					return LI({ class: todo.done()? "done": "", onclick: ctrl.done(todo) }, todo.text);
				})
			])
		]
	};
}
```

This will make the list of todos clickable, and put a strike-through the todo when it is set to "done".


