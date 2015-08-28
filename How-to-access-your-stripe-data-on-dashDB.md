# Accessing your stripe data in dashDB
To access your stripe data in dashDB you can use the DashDB web console in Bluemix or connect your favorite third party application to the database.

## Accessing your stripe data using the dashDB web console 
1. Direct your web browser to https://console.ng.bluemix.net/ and log in using your IBM ID.
2. Open the _DASHBOARD_ and locate the dashDB service that your data pipes application is bound to. The service is named _pipes-dashdb-service_ by default.
	![Locate the dashDB service instance for the pipes application](images/bluemix_service_list.png)
3. Double click on the dashDB service icon.
4. Click **Launch**. The _dashDB: Home_ screen is displayed in a new browser window.
	![Open the dashDB home screen](images/bluemix_dashdb_launch.png)
5. Select the **Tables** tab from the menu on the left hand side.
	![Locate the dashDB service instance for the pipes application](images/bluemix_dashdb_navigation.png)
5. Select the **DASH_____** schema and open the **Table Name** dropdown. Your stripe data is stored in tables named `st_<stripe_object_type>`. Refer to the reference below for detailed information.	
![Stripe data tables in dashDB](images/bluemix_dashdb_tables.png)

## Accessing your stripe data using a third-party tool
1. Direct your web browser to https://console.ng.bluemix.net/ and log in using your IBM ID.
2. Open the _DASHBOARD_ and locate the pipes application.
	![Locate the pipes application on the Bluemix dashboard](images/bluemix_pipes_app.png)
2. Open the _dashboard_ and locate the pipes application.
3. Double click on the application icon.
4. Locate the dashDB service entry icon and click on the **Show Credentials** link.
	![Access the dashDB connectivity information](images/bluemix_access_dashdb_credentials.png)
5. Use the displayed information in your favorite third-party application to access your stripe data, which is stored in tables named `st_<stripe_object_type>`.  Refer to the reference below for detailed information.	
	![View dashDB connectivity information](images/bluemix_view_dashdb_credentials.png)

## Stripe data reference

The pipes application utilizes the Stripe API to fetch billing information from your account. This information is represented by objects, which are documented at https://stripe.com/docs/api. Each Stripe object maps to one or more tables in your dashDB on Bluemix.
![TODO](images/placeholder.png)