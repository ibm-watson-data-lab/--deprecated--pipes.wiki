**Introduction**  
Simple Data Pipes is using the DataWorks DataLoad APIs to programmatically create activities for moving data from Cloudant to DashDB (Swagger documentation [here](https://www.ng.bluemix.net/docs/api/content/api/dataworks/data-load/index.html)). In the course of building this project, we realized that there no DataWorks client library for nodejs existed, so we took this opportunity to start one.  
_Note: At this time, the client library is embedded in the Simple Data Pipe project, but the goal is to move it to its own repo very soon._  
This post provide documentation on how to use the DataWorks client library for Nodejs.

**How to use the library** 
```javascript
var dataworks = require("dataworks");
var dwInstance = new dataworks();
dwInstance.listActivities( function( err, activities ){
   if ( err ){
	console.log( "Unable to get list of activities: " + err );
	return callback( err );
   }
   console.log( "activities: " + require('util').inspect( activities ) );
});
...
```  

Let's take a deeper look at what's happening behind the "var dwInstance = new dataworks();" code.  
By default the library will automatically try to find a service bound to the application using a regular expression that contains the word "dataworks" in its name. If you know the service you want to bind to, you can always pass it as an option object like so: 
```javascript  
var dwInstance = new dataworks({dwServiceName: "myDataWorksServiceName"});
```  
Once the DataWorks service is found, 