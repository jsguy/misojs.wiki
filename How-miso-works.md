## Routing

The routing can be defined in one of two ways - by using a naming convention as follows:

|Action 		|Method 		|URL 						|Description|
|---------------|---------------|---------------------------|-----------|
|index 		|GET 		|[controller] + 's'			|List the items|
|edit 		|GET 		|[controller]/[id]			|Display a form to edit the item|
|delete 		|POST 		|[controller]/[id]/delete 	|Deletes an item|
|new 		|GET 		|[controller]/new 			|Display a form to add a new item|
|create 		|POST 		|[controller] 				|Creates a new item|
|update 		|POST 		|[controller]/[id] 			|Updates an item|

Or through the `/cfg/routes.json` config file:

```javascript
{
	"[Path]": { "method": "[Method]", "name": "[Route name]", "action": "[action]" }
}
``` 

Where:

* _Path_ is the URI path we want, including any parameters

```javascript
{
	"/": { "method": "get", "name": "home", "action": "index" }
}
``` 

Routing patters