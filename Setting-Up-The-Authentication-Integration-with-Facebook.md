The OAuthAuthenticationModule registers now a config section (OAEConfig) in its initialization process. This makes it easy to configure the provider's parameters for Google, Facebook and Amazon external login.

This example tutorial explains how to create a Facebook application in order to integrate the authentication process with Facebook:

* [Part 1: Setting Up a Facebook Application](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/Setting-Up-The-Authentication-Integration-with-Facebook#part-1-setting-up-a-facebook-application)
* [Part 2: Setting Up The Sitefinity Facebook Login](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/Setting-Up-The-Authentication-Integration-with-Facebook#part-2-setting-up-the-sitefinity-facebook-login-)
* [Part 3: Testing the setup](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/Setting-Up-The-Authentication-Integration-with-Facebook#part-3-testing-the-setup)

[< Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)

Part 1: Setting Up a Facebook Application
---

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


Part 2: Setting Up The Sitefinity Facebook Login 
---

1. Follow the instructions on the [How to integrate the OauthExternalAuthentication project with your Sitefinity instacne](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/How-to-integrate-the-OauthExternalAuthentication-project-with-your-Sitefinity-instacne) page.  
Use the values that you saved on Step #5 of "Setting Up a Facebook Application" above.

1. Create 2 pages : Login Page and Landing Page   
![](http://img809.imageshack.us/img809/6258/pagesqj.png)

1. Open the Login page for editing.

1. Drag and drop the OAuthLogin widget:   
![](http://img442.imageshack.us/img442/9124/dragwidget.png)

1. Edit the properties of the widget and select the landing page to point the previously created Landing page.  
![](http://img515.imageshack.us/img515/2631/setlandingpage.png)

1. Click Save and Publish the page.

1. Open Landing page and fill place the Profile widget on it  
![](http://img4.imageshack.us/img4/3070/profilewidget.png)

1. Publish the page.

Part 3: Testing the setup
---

1. Open the Login Page.  
![](https://a248.e.akamai.net/camo.github.com/aa715c0caf91b55e57baf8655225b6a6c25023a3/687474703a2f2f696d6739302e696d616765736861636b2e75732f696d6739302f313435382f3875762e706e67)

1. Click on the Facebook link. You will be redirected to Facebook.  
![](http://img191.imageshack.us/img191/2679/redirtofb.png)

1. Click Okay.

1. If you haven't logged in to this web application before, you will be redirected to the landing page.  
![](http://img29.imageshack.us/img29/5421/fillprofilesettings.png)


[< Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)