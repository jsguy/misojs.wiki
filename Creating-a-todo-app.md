In this article we will create a functional todo app - we recommend you first read the [Getting started](https://github.com/jsguy/misojs/wiki/Getting-started) article, and understand the miso fundamentals such as where to place models and how to create a miso controller.


## Todo app

We will now create a new app using the [single url pattern](https://github.com/jsguy/misojs/wiki/Patterns#single-url-mvc), which means it handles all actions autonomously, plus looks a lot like a normal mithril app.

In `/mvc` save a new file as `todo.js` with the following content: 

```javascript
var m = require('mithril');

var self = module.exports.index = {
	models: {},
	controller: function(params) {
		var ctrl = this;
		return ctrl;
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
	todo: function(data){
		this.text = data.text;
		this.done = m.p(data.done == "false"? false: data.done);
		this._id = data._id;
	}
},
```

Each line in the model does the following:

* `this.text` - The text that is shown on the todo
* `this.done` - This represents if the todo has been completed - we ensure that we handle the "false" values correctly, as ajax responses are always strings.
* `this._id` - The key for the todo

The model can now be used to store and retreive todos - miso automatically picks up any objects on the `models` attribute of your mvc file, and maps it in the API. We will soon see how that works. Next add the following code as the controller:

```javascript
controller: function(params) {
	var ctrl = this,
		myTodos = [{text: "Learn miso"}, {text: "Build miso app"}];
	ctrl.list = Object.keys(myTodos).map(function(key) {
		return new self.models.todo(myTodos[key]);
	});
	return ctrl;
},
```

This does the following:

* Creates `myTodos` which is a list of objects that represents todos
* `this.list` - creates a list of todo model objects by using `new self.models.todo(...` on each myTodos object.
* `return this` must be done in all controllers, it makes sure that miso can correctly get access to the controller object.

Note: we always create a local variable `ctrl` that points to the controller, as it can be used to access variables in the controller from nested functions. You will see this usage later on in this article.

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

This will iterate on your newly created list of todo model objects and display the on screen. Your todo app should now look like this:

```javascript
var m = require('mithril');

var self = module.exports.index = {
	models: {
		todo: function(data){
			this.text = data.text;
			this.done = m.p(data.done == "false"? false: data.done);
			this._id = data._id;
		}
	},
	controller: function(params) {
		var ctrl = this,
			myTodos = [{text: "Learn miso"}, {text: "Build miso app"}];
		ctrl.list = Object.keys(myTodos).map(function(key) {
			return new self.models.todo(myTodos[key]);
		});
		return ctrl;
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

Next let us add a [view mode](http://lhorie.github.io/mithril-blog/what-is-a-view-model.html) to the controller. A view model is simply a model that contains data about the view, and auxillary functionality, ie: data and other things that we don't want to persist. Add this to the controller:

```javascript
ctrl.vm = {
	done: function(todo){
		return function() {
			todo.done(!todo.done());
		}
	}
};
```

This method will return a function that toggles the `done` attribute on the passed in todo. 

<blockquote>
You might be tempted to put this functionality into the model, but in miso, we need to strictly keep data in the data model, as we are able to persist it.
</blockquote>

Next update the view to:

```javascript
view: function(ctrl) {
	with(sugartags) {
		return [
			STYLE(".done{text-decoration: line-through;}"),
			UL([
				ctrl.list.map(function(todo){
					return LI({ class: todo.done()? "done": "", onclick: ctrl.vm.done(todo) }, todo.text);
				})
			])
		]
	};
}
```

This will make the list of todos clickable, and put a strike-through the todo when it is set to "done", neat!

Now let us add a counter, to show how many todos are left, put this into the view model you created in the previous step:

```javascript
left: function(){
	var count = 0;
	ctrl.list.map(function(todo) {
		count += todo.done() ? 0 : 1;
	});
	return count;
}
```

And in the view, add the following above the UL:

```javascript
H1("Todos - " + ctrl.vm.left() + " of " + ctrl.list.length + " remaining"),
```
This will now display a nice header showing how many todos are left.

Next let us add an input field, so you can add new todos, in the view model, (the `ctrl.vm` object), add the following line:

```javascript
input: m.p("")
```

In the controller, add:

```javascript
ctrl.addTodo = function(e){
	var value = ctrl.vm.input();
	if(value) {
		var newTodo = new self.models.todo({
			text: ctrl.vm.input(),
			done: false
		});
		ctrl.list.push(newTodo);
		ctrl.vm.input("");
	}
	e.preventDefault();
	return false;
};
```

This function creates a new todo based on the input text, and adds it to the list of todos.

And in the view just below the UL, add:

```javascript
FORM({ onsubmit: ctrl.addTodo }, [
	INPUT({ type: "text", value: ctrl.vm.input, placeholder: "Add todo"}),
	BUTTON({ type: "submit"}, "Add")
])
```

As you can see, we assign the `addTodo` method of the controller to the onsubmit function of the form, so that it will correctly add the todo when you click the "Add" button.

Next, let us add the ability to archive old todos, add the following into the controller:

```javascript
ctrl.archive = function(){
	var list = [];
	ctrl.list.map(function(todo) {
		if(!todo.done()) {
			list.push(todo); 
		}
	});
	ctrl.list = list;
};
```

And this button below the H1:

```javascript
BUTTON({ onclick: ctrl.archive }, "Archive"),
```

And you can now archive your todos. This completes the todo app functionally, your complete todo app should look like this:

```javascript
var m = require('mithril'),
	sugartags = require('mithril.sugartags')(m),
	bindings = require('../server/mithril.bindings.node.js')(m),
	miso = require('../server/miso.util.js'),
	api = require('../system/api.server.js')(m, this);

var self = module.exports.index = {
	models: {
		todo: function(data){
			this.text = data.text;
			this.done = m.prop(data.done == "false"? false: data.done);
			this._id = data._id;
		}
	},
	controller: function(params) {
		var ctrl = this,
			myTodos = [{text: "Learn miso"}, {text: "Build miso app"}];

		ctrl.list = Object.keys(myTodos).map(function(key) {
			return new self.models.todo(myTodos[key]);
		});

		ctrl.addTodo = function(e){
			var value = ctrl.vm.input();
			if(value) {
				var newTodo = new self.models.todo({
					text: ctrl.vm.input(),
					done: false
				});
				ctrl.list.push(newTodo);
				ctrl.vm.input("");
			}
			e.preventDefault();
			return false;
		};

		ctrl.archive = function(){
			var list = [];
			ctrl.list.map(function(todo) {
				if(!todo.done()) {
					list.push(todo); 
				}
			});
			ctrl.list = list;
		};

		ctrl.vm = {
			left: function(){
				var count = 0;
				ctrl.list.map(function(todo) {
					count += todo.done() ? 0 : 1;
				});
				return count;
			},
			done: function(todo){
				return function() {
					todo.done(!todo.done());
				}
			},
			input: m.p("")
		};

		return ctrl;
	},
	view: function(ctrl) {
		with(sugartags) {
			return [
				STYLE(".done{text-decoration: line-through;}"),
				H1("Todos - " + ctrl.vm.left() + " of " + ctrl.list.length + " remaining"),
				BUTTON({ onclick: ctrl.archive }, "Archive"),
				UL([
					ctrl.list.map(function(todo){
						return LI({ class: todo.done()? "done": "", onclick: ctrl.vm.done(todo) }, todo.text);
					})
				]),
				FORM({ onsubmit: ctrl.addTodo }, [
					INPUT({ type: "text", value: ctrl.vm.input, placeholder: "Add todo"}),
					BUTTON({ type: "submit"}, "Add")
				])
			]
		};
	}
};
```

Next we recommend you read

[Creating a todo app part 2 - persistence](https://github.com/jsguy/misojs/wiki/Creating-a-todo-app-part-2-persistence), where we will go through adding data persistence functionality.