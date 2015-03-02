The data adaptors in miso are a way to create a RESTful endpoint that you can interact with in an easy to use API.

## Extending an adaptor

If you want to add your own methods to an endpoint, you can simply extend one of the existing endpoints, for example, to extend the `flatfiledb` API, create a new directory and file in `/modules/adaptor/adapt/adapt.adaptor.js`:

```javascript
var db = require('../../../system/adaptor/flatfiledb/api.server.js');

module.exports = function(m){
	var ad = db(m);
	ad.hello = function(cb, err, args){
		cb("world");
	};
	return ad;
};
```

Then add the adaptor to the `/cfg/server.development.json` file like so:

```javascript
"adaptor": "adapt"
```

Then require the new adaptor file in your mvc file like so:

```javascript
db = require('../modules/adaptor/adapt/api.server.js')(m);
```

You can now add an adaptor call in the controller like so:

```javascript
db.hello({}).then(function(data){
// do something with data.result
});
```

The complete mvc example looks like so:

```javascript
var m = require('mithril'),
	miso = require('../server/miso.util.js'),
	sugartags = require('mithril.sugartags')(m),
	db = require('../modules/adaptor/adapt/api.server.js')(m);

var edit = module.exports.edit = {
	models: {
		hello: function(data){
			this.who = m.prop(data.who);
		}
	},
	controller: function(params) {
		var ctrl = this,
			who = miso.getParam('adapt_id', params);

		db.hello({}).then(function(data){
			ctrl.model.who(data.result);
		});

		ctrl.model = new edit.models.hello({who: who});
		return ctrl;
	},
	view: function(ctrl) {
		with(sugartags) {
			return DIV("G'day " + ctrl.model.who());
		}
	}
};
```