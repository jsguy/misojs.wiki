In this article we will add data persistence functionality to our todo app from the [Creating a todo app](https://github.com/jsguy/misojs/wiki/Creating-a-todo-app) article. We recommend you first read that as we are going to use the app you made in this article, so if you don't already have one, grab a copy of it [from here](https://github.com/jsguy/misojs/wiki/Creating-a-todo-app#completed-todo-app), and save it in `/mvc/todo.js`.

First add the `flatfiledb` adaptor to the `cfg/server.development.json` file:

```javascript
"adaptor": "flatfiledb"
```

This makes miso load the adaptor and expose it at the configured API url, default is "/api" + adaptor name, so for the flatfiledb it will be `/api/flatfiledb`. This is all abstracted away, so you do not need to worry about what the URL is when using the api - you simply call the method you want, and the miso adaptor takes care of the rest.

Now require the db api at the the top of the todo.js file:

```javascript
db = require('../system/adaptor/flatfiledb/api.server.js')(m);
```

Next add the following in the `ctrl.addTodo` function underneath the line that reads `ctrl.vm.input("");`:

```javascript
db.save({ type: 'todo.index.todo', model: newTodo } ).then(function(res){
	newTodo._id = res.result;
});
```

This will save the todo to the database when you click the "Add" button.

Let us take a quick look at how the adaptor works - the way that you make requests to the adaptor depends entirely on which adaptor you are using, for example for the flatfiledb, we have:

| Method | Action | Parameters |
|--------|--------|------------|
| save   | Save or updates a model | { type: TYPE, model: MODEL } |
| find   | Finds one or more models of the give type | { type: TYPE, query: QUERY } |
| remove | Removes an instance of a model | { type: TYPE, id: ID } |

Where the attributes are:

| Attribute | Use |
|-----------|-----|
| TYPE      | The namespace of the model, say you have todo.js, and the model is on `module.exports.index.modeules.todo`, the type would be "todo.index.todo" |
| MODEL     | This is an object representing the model - eg: a standard mithril model |
| QUERY     | An object with attributes to filter the query results |
| ID        | A unique ID for a record |

Every method returns a [mithril style promise](http://lhorie.github.io/mithril/mithril.deferred.html#differences-from-promises-a-), which means you must attach a `.then` callback function.
Be sure to check the methods for each adaptor, as each will vary, depending on the functionality.

Now, let us add the capability to load our todos, add the following to the start of the controller, just after the `var ctrl = this`:

```javascript
db.find({type: 'todo.index.todo'}).then(function(data) {
	ctrl.list = Object.keys(data.result).map(function(key) {
		return new self.models.todo(data.result[key]);
	});
});
```

This will load your todos when the app loads up. Be sure to remove the old static list, ie: remove these lines:

```javascript
myTodos = [{text: "Learn miso"}, {text: "Build miso app"}];

ctrl.list = Object.keys(myTodos).map(function(key) {
	return new self.models.todo(myTodos[key]);
});
```

Now you can try adding a todo, and it will save and load!

Next let us add the ability to remove your completed todos in the archive method - extend the `if` statement by adding an `else` like so: 

```javascript
} else {
	api.remove({ type: 'todo.index.todo', _id: todo._id }).then(function(response){
		console.log(response.result);
	});
}
```

This will remove the todo from the data store.

You now have a complete todo app, your app should look like this:

```javascript
var m = require('mithril'),
	sugartags = require('mithril.sugartags')(m),
	bindings = require('../server/mithril.bindings.node.js')(m),
	db = require('../system/adaptor/flatfiledb/api.server.js')(m);

var self = module.exports.index = {
	models: {
		todo: function(data){
			this.text = data.text;
			this.done = m.prop(data.done == "false"? false: data.done);
			this._id = data._id;
		}
	},
	controller: function(params) {
		var ctrl = this;

		db.find({type: 'todo.index.todo'}).then(function(data) {
			ctrl.list = Object.keys(data.result).map(function(key) {
				return new self.models.todo(data.result[key]);
			});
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
				db.save({ type: 'todo.index.todo', model: newTodo } ).then(function(res){
					newTodo._id = res.result;
				});
			}
			e.preventDefault();
			return false;
		};

		ctrl.archive = function(){
			var list = [];
			ctrl.list.map(function(todo) {
				if(!todo.done()) {
					list.push(todo); 
				} else {
					db.remove({ type: 'todo.index.todo', _id: todo._id }).then(function(response){
						console.log(response.result);
					});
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