The data adaptors in miso are a way to create a RESTful endpoint that you can interact with via an easy to use API.

<blockquote>
Note: you must enable your adaptor by adding it to the "adaptor" attribute in the `/cfg/server.development.json` file, or whatever environment you are using.
</blockquote>

## How does an adaptor work?

The adaptors in miso do a number of things:

* Allow database access via a thin wrapper, for example to access mongodb, we wrap the popular [mongoose npm](https://www.npmjs.com/package/mongoose) ODM package
* Waits till mithril is ready - mithril has a unique feature ensures the view doesn't render till data has been retrieved - the adaptor makes sure we adhere to this
* Adaptors can work as a proxy, so if you want to access a 3rd party service, an adaptor is a good way to do that - you can then also build in caching, or any other features you may wish to add.
* Adaptors can be restricted by permissions (coming soon) 

## How should you use adaptors

There are numerous scenarios where you might want to use an adaptor:

* For database access (miso comes with a bunch of database adaptors)
* For calling 3rd party end-points - using an adaptor will allow you to create caching and setup permissions on the end-point
 
## Extending an existing adaptor

If you want to add your own methods to an adaptor, you can simply extend one of the existing adaptors, for example, to extend the `flatfiledb` API, create a new directory and file in `/modules/adaptor/adapt/adapt.adaptor.js`:

```javascript
var db = require('../../../system/adaptor/flatfiledb/flatfiledb.adaptor.js');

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

## Creating custom adaptors

You can add your own custom adaptors in the `/modules/adaptors` directory, they have the same format as the included adaptors, here is an example adaptor that calls the flickr API:

```javascript
//	endpoint adaptor to make http requests via flickr
var request = require('request'),
	miso = require('../../../server/miso.util.js'),
	//	Parse out the unwanted parts of the json
	//	typically this would be run on the client
	//	we run this using "request" on  the server, so
	//	no need for the jsonp callback
	jsonParser = function(jsonpData){
		var json, startPos, endPos;
		try {
			startPos = jsonpData.indexOf('({');
			endPos = jsonpData.lastIndexOf('})');
			json = jsonpData
				.substring(startPos+1, endPos+1)
				.split("\n").join("")
				.split("\\'").join("'");

			return JSON.parse(json);
		} catch(ex) {
			console.log("ERROR", ex);
			return "{}";
		}
	};

module.exports = function(utils){
	return {
		photos: function(cb, err, args){
			args = args || {};
			var url = "http://api.flickr.com/services/feeds/photos_public.gne?format=json";
			//	Add parameters
			url += miso.each(args, function(value, key){
				return "&" + key + "=" + value;
			});

			request(url, function (error, response, body) {
				if (!error && response.statusCode == 200) {
					cb(jsonParser(body));
				} else {
					err(error);
				}
			});
		}
	};
};
```

To use it in your mvc file, simply:

```javascript
flickr = require('../modules/adaptor/flickr/api.server.js')(m);
```

And then call it like so in your controller:

```javascript
flickr.photos({tags: "Sydney opera house", tagmode: "any"}).then(function(data){
	ctrl.model.flickrData(data.result.items);
});
```

