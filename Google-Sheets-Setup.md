# Google Sheets Setup
This guide will go through the process of how to setup Google Sheets API with this project.

## Initial Google Sheets API Setup
- Visit the [Google Sheets API](https://developers.google.com/sheets/api) site and log in.
- At the top of the page, click on the *Guides* tab.
	- On the main page under *Spreadsheet ID*, follow the information given to find and copy the *spreadsheetID* of the Google Sheets spreadsheet you intend on using.
	- On the sidebar on the left of this page, click on *Browser* under the Quickstart menu.
	- On the main part of the site, click on the *Enable the Google Sheets API* button.
		- When the pop up windows appears, name your API and close the following pop up window.
- Visit the [Google Developer Console](https://console.developers.google.com/) and ensure you're logged in with the same account as before.
- Next to the Google API logo in the upper left of the page, use the drop down menu to select the API you have created.
- Click on the *Credentials* link in the left side bar.
- Under the Service Accounts, click on the link on the right that says *Manage Service Accounts*.
- At the top of the Service Account page, click on *+ Create Service Account*.
	- In the Create Service Account, name your service account, give it a description and click *Done*.
	- After this has finished, you should be returned to the Service Accounts page.
- Click on the newly created service account in the list.
	- Under *Service account details*, copy the *Unique ID* field as this will be your Client ID.
	- Near the bottom of the page under **Keys**, use the **Add Key** drop down and create a new key.
		- When the pop up window appears, select *P12* and click **Create**.
		- Close the following pop up as the private key password will not be needed.
		- The download for the certificate should begin automatically.
- Once the download has completed, inital setup is now complete.

## Adding Google Sheets Credentials to the Project
- In the resource folder of the Sync Service microservice, copy the Google Sheets API credential file that you created.
- Add these following enviroment variables:
	- *sheets_service_clientID*
		- Set this to the *Unique ID* you copied from your *Service account details*
	- *sheets_service_credentialsFilePrefix*
		- Set this to the filename of your credential file, without the '.p12' extention.
	- *sheets_service_spreadSheetID*
		- Set this to the spreadsheetID of the Google Sheet spreadsheet you are using.