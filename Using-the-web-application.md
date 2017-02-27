## Using the web application

### Deploy

1\. Open IIS (_run_ then _inetmgr_)

2\. Import the application as shown below

![ImportApplication.png](http://download-codeplex.sec.s-msft.com/Download?ProjectName=quickreview&DownloadId=614803 "ImportApplication.png")

3\. Select the package containing the MVC app

![SelectPackage.png](http://download-codeplex.sec.s-msft.com/Download?ProjectName=quickreview&DownloadId=614804 "SelectPackage.png")

4\. Click Next twice

5\. Set the application path

![SetApplicationPath.png](http://download-codeplex.sec.s-msft.com/Download?ProjectName=quickreview&DownloadId=614805 "SetApplicationPath.png")

6\. Click Finish

### Configure

1\. Add an application pool

![AddApplicationPool.png](http://download-codeplex.sec.s-msft.com/Download?ProjectName=quickreview&DownloadId=614799 "AddApplicationPool.png")

2\. Set enable 32-bit Applications to _true_.

![Enable 32-Bit Applications.png](http://download-codeplex.sec.s-msft.com/Download?ProjectName=quickreview&DownloadId=614800 "Enable 32-Bit Applications.png")

3\. Set the app to use the newly created app pool

![SetApplicationPool.png](http://download-codeplex.sec.s-msft.com/Download?ProjectName=quickreview&DownloadId=614806 "SetApplicationPool.png")

4\. Click on ASP.NET Impersonation

![Impersonation1.png](http://download-codeplex.sec.s-msft.com/Download?ProjectName=quickreview&DownloadId=614801 "Impersonation1.png")

5\. Set the credentials of the user currently logged in to the server

![Impersonation2.png](http://download-codeplex.sec.s-msft.com/Download?ProjectName=quickreview&DownloadId=614802 "Impersonation2.png")

6\. Change the Urls to TFS

![Change ApplicationSettings.png](http://download-codeplex.sec.s-msft.com/Download?ProjectName=quickreview&DownloadId=615126 "Change ApplicationSettings.png")

### How to use it?

By default the current user's shelvesets will be displayed.
Clicking on a shelveset will show the details of the change.
Clicking on the _Copy Report_ button will copy the content of the change in the clipboard and open an email.
The user then just needs to paste.
