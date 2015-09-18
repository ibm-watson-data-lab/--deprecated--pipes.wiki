Simple Data Pipes includes two sample connectors, which you can use as a template to build your own connector. 

### Exploring the sample connector

**To enable the sample connector**
 1. Clone this repository.  
 2. Navigate to the `connector_templates` directory.   
 3. Copy the `SampleConnector` directory to the `server\connectors` directory.  
 4. Deploy the Simple Data Pipe application to Bluemix as described in the [readme](https://github.com/ibm-cds-labs/pipes/blob/master/README.md):

  ````
   cf create-service cloudantNoSQLDB Shared pipes-cloudant-service
   cf create-service dashDB Entry pipes-dashdb-service
   cf create-service DataWorks free pipes-dataworks-service
   cf push
  ````

**To explore the sample connector**
 1. Open the Simple Data Pipe web console.
 2. Create a new SampleConnector-based pipe.  
 3. In the _connect_ tab enter any string for _consumer key_ and _consumer secret_.   

### Building your own connector

**To build your own connector based on the sample**  


