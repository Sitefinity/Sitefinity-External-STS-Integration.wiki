This example tutorial explains how to create a Facebook application in order to integrate the authentication process with Facebook.

1. Setting Up a Facebook Application
===

1. Navigate to [Facebook developer's page](https://developers.facebook.com/).

1. Click on Apps
![Apps link](http://img839.imageshack.us/img839/2170/appsp.png)

1. Create on Create New App
![Create New App](http://img822.imageshack.us/img822/2348/createnew.png)

1. Fill the basic settings for the new application and click Continue
![Basic app settings](http://img689.imageshack.us/img689/2994/fillsettings1.png)

1. Fill in additional settings for your application
![Additional settings](http://img19.imageshack.us/img19/7774/fillsettings2.png)  
**Write down** the App ID and the App Secret. Fill the App domain URLS with your corresponding domains.  
You need to specify that you are going to use the Facebook API from a website and also define the URL from which the API will be referenced. 
When the test is done, you need to disable this Sandbox. Then your application will be available to other users as well. Otherwise your app will be available only for the sandbox test users and other users will not be able to login.  
**Note:** After the user is redirected from your Sitefinity instance to Facebook for authentication, they will be redirected back to Sitefinity. This is done with JavaScript in the web browser, so your application is not required to be accessible/visible outside of your network. 


2. Setting Up The Sitefinity Facebook Login 
===
















[Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)