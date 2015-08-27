# Authorizing pipes vNext to access your stripe.com account

Before you can use pipes vNext to copy billing information into your data warehouse, you have to grant the application read only access to your data.

1.	Direct your browser to https://dashboard.stripe.com/login.
2.	Login using your stripe.com credentials.
3.	Open your account settings (**Your account** > **Account Settings**).
     ![open stripe.com account settings](https://raw.githubusercontent.com/ibm-cds-labs/dW/master/images/pipes/stripe/stripe_navigate_to_account_settings.png)
4.	Retrieve the API keys for your account.
	* Open the **API Keys** tab.
	 ![Open the **API Keys** tab](https://raw.githubusercontent.com/ibm-cds-labs/dW/master/images/pipes/stripe/stripe_account_settings_api_keys_tab.png)
 	* Copy the values shown for **Test Secret Key** and **Live Secret Key** into a text file.
 	 ![Copy API keys](https://raw.githubusercontent.com/ibm-cds-labs/dW/master/images/pipes/stripe/stripe_account_keys.png)
5.	Configure the stripe platform settings for pipes vNext.
	* Open the **Connect** tab.
	* Select the **Platform Settings** tab.
	* Click **Register your platform**.
	 ![Register your platform](https://raw.githubusercontent.com/ibm-cds-labs/dW/master/images/pipes/stripe/stripe_account_register_platform.png)
	* In the _standalone accounts_ section enter the following information
		1.	_Name_ (of the application, which can be any unique identifier, such as Simple Data Pipes)
		2.	_Website URL_ (optional)
		3.	_Redirect URIs_ for Development and Production environments. The URIs are the same for both: `https://your_pipes_host_name.mybluemix.net/authCallback`, where _your_pipes_host_name_ refers to your running instance of pipes vNext.
	* Copy the _client_id_ values displayed for production and development into a text file. You will need to provide this information later when you configure your stripe data pipes. 
	 ![Register your platform](https://raw.githubusercontent.com/ibm-cds-labs/dW/master/images/pipes/stripe/stripe_account_register_platform2.png)
	* Click **Done**.

# Copying data from stripe.com to dashDB 

1.	Direct your web browser to `https://your_pipes_host_name.mybluemix.net/`, where _your_pipes_host_name_ refers to your running instance of pipes vNext.
2.	Create a new pipe
	* Expand the _Pipes_ drop-down menu on the upper right hand side.
	* From the _Create new Pipe_ drop-down menu select **Stripe**.
3.	Enter a _unique pipe name_ and _description_.
4.	In the _Connect_ tab enter the following information:
	* Consumer key (_client_id_ field from the stripe.com platform settings)
	* Consumer secret (_API key_ from the stripe.com platform settings)
	Note: Use the information you’ve collected during your stripe setup. Choose the development client id and API key to access any test data you might have defined on stripe.com or the production client id and API key for live data.
5.	Click **Connect to Stripe** to start the authorization process.
	You will be redirected to stripe.com.
6.	If prompted, enter your stripe user credentials.
7.	If the following dialog is displayed, click **Skip this account form** to grant pipes vNext read-only access to your billing data.
 	 ![Grant the pipes application read-only access to your billing information](https://raw.githubusercontent.com/ibm-cds-labs/dW/master/images/pipes/stripe/stripe_registration_redirect.png)
8.	You will be redirected to the pipes vNext application. Click **Save** and **continue**.
	Note: After you complete this step, your instance of Pipes vNext has read-only access to all data your in your stripe account. This is reflected your account settings:
	* Open a web browser to https://dashboard.stripe.com/login.
	* Login using your stripe.com credentials.
	* Open your account settings (**Your account** > **Account Settings**).
	* Select the **Connect** tab.
	* Select the **Connected Applications** tab.
		![Pipes application is connected to your stripe account](https://raw.githubusercontent.com/ibm-cds-labs/dW/master/images/pipes/stripe/stripe_connected_applications.png)
	You can revoke access at any time.
		![Revoke access for the pipes application](https://raw.githubusercontent.com/ibm-cds-labs/dW/master/images/pipes/stripe/stripe_connected_applications_revoke_access.png)
9.	Pick a specific stripe object type (_customer_ etc) or all object types (**All Tables**) in the _Pick Tables_ tab.
10.	Click **save** and **continue**.
11.	**Enter a time** when to run the pipe or click **Skip**.If you decided to skip, click **Run now** on the next tab, called _Activity_.
12.	Wait for the data transfer to complete. This will take several minutes.  
13.	After data has completed, click **View details** to open the summary. In this example, 52 stripe objects were transferred to dashDB.
14.	Click **Details** to review the exact record count and important messages.
 
