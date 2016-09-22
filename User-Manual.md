# How to deploy and configure on HCP
## How to deploy the Java application
1. Download the source code of [the project](https://github.com/luckyliwen/projectMng)
2. Import the maven project in Eclipse
3. Compile it
4. Deploy the project to HCP 

## How to deploy UI5 application
1. Get source code from [https://github.com/luckyliwen/projectui5](https://github.com/luckyliwen/projectui5)
2. Create a ZIP file which contain all the files
2. Create a HTML5 application by import the zip file


## How to configure the destination (As UI5 application need access the OData service exposed by Java)
Create a HTTP destination like following setting
*  Name:  projectodata
*       Type: HTTP
*       URL:  https://projectmngxxxtrial.hanatrial.ondemand.com/projectMng  (Here is the URL for you deployed Java application)
*       Proxy Type: Internet
*       Authentication: AppToAppSSO


# How to display Chinese character
Now the event registration tool support download the content to CSV file. If user directly double click the file to open it by Excel, it will display messy code if the content have the Chinese character. The issue can be solved by following solution:
 1. Download the file by click  the Excel icon
 2. Open excel, switch to the "Data" menu and click "From Text" to import from the CSV file
 3. Choose "Delimited" and "65001: Unicode (UTF-8)" for the File origin
 4. Check the "Comma" then press "Next" button.
You can refer above step 2 to step 4 in following picture.
 