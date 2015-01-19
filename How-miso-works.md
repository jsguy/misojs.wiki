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
	"[Pattern]": { "method": "[Method]", "name": "[Route name]", "action": "[Action]" }
}
``` 

Where:

* Pattern - the [route pattern](#routing-pattern) we want, including any parameters
* Method - one of 'GET', 'POST', 'PUT', 'DELETE'
* Route name - name of your route file from /mvc
* Action - name of the action to call on your route file from /mvc

Example:

```javascript
{
	"/": { "method": "get", "name": "home", "action": "index" }
}
``` 

This will map `home.index` to the root of the URL

_Note:_ The routing config will override any automatic defined routes, so if you need multiple routes to point to the same action,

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
