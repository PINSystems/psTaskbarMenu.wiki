<h1>Welcome to the psTaskbarMenu Wiki!</h1>
* Current Version: 1.0.1.0 <br/>
* <a href="https://www.pinsystems.com/apps/psTaskbarMenu.aspx">Application Site/Documentation</a> <br/>
* <a href="https://raw.githubusercontent.com/PINSystems/psTaskbarMenu_Release/main/psTaskbarMenu_1.0.1.0_history.txt">Version History</a> <br/>
* <a href="https://github.com/PINSystems/psTaskbarMenu_Release/raw/main/psTaskbarMenu_1.0.1.0_app.zip">Download</a> <br/>
* <a href="https://raw.githubusercontent.com/PINSystems/psTaskbarMenu_Release/main/psTaskbarMenu_1.0.1.0_detail.json">Version Details</a> <br/>
<br/>
<hr/>
<h1>News</h1>
<b>Version 1.0.1.0 has been released!</b><br/>
This version includes a substantial upgrade to how application integrity 
is validated. Version details and downloads have moved (link above). psTaskbarMenu now validates the download 
package hash before executing an update. It also includes file validation logic. Application files are hashed 
and those hashes are compared against release file hashes. Along with adding these security features, we 
wanted to change how aplication information is retrieved and updates processed. If for some reason our file 
hosting changes it can be updated via the psTaskbarMenu file. Note: This .xmlini file is included in the 
application folder and subsequently validation logic, so if validation is successful, the original URLs are 
still configured. Validation takes place during upgrade and when the new Validate link is clicked on the 
About user interface. <br/>
<br/>
<b>What does this mean?</b><br/>
psTaskbarMenu verion 1.0.0.14 and below will not update automatically to 1.0.1.0.  
We apologize for the inconvenience, but these updates increase security substantially and are worth the pain.<br/>
<br/>
<h2>How do I upgrade from version 1.0.0.n to 1.0.1.0+?</h2>
Please see: <a href="https://github.com/PINSystems/psTaskbarMenu/wiki/Manually-Upgrading-psTaskbarMenu">Manually Updating psTaskbarMenu</a> <br/>
<br/>
<h1>Coming Soon...</h1>
* In the near future, hopefully v1.0.1.1, we'll get started researcing code signing. <br/>
<br/>
<br/>



