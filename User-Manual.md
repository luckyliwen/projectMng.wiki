# How to display Chinese character
Now the event registration tool support download the content to CSV file. If user directly double click the file to open it by Excel, it will display messy code if the content have the Chinese character. The issue can be solved by following solution:
1. 1. 1. 1. Download the file by click  the Excel icon
1. 1. 1. 2. Open excel, switch to the "Data" menu and click "From Text" to import from the CSV file
1. 1. 1. 3. Choose "Delimited" and "65001: Unicode (UTF-8)" for the File origin
1. 1. 1. 4. Check the "Comma" then press "Next" button.
You can refer above step 2 to step 4 in following picture.
 