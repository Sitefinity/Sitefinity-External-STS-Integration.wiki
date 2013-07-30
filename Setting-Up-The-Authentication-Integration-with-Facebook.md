>  [Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki) / Setting Up The Authentication Integration with Facebook

The OAuthAuthenticationModule registers now a config section (OAEConfig) in its initialization process. This makes it easy to configure the provider's parameters for Google, Facebook and Amazon external login.

This example tutorial explains how to create a Facebook application in order to integrate the authentication process with Facebook:

* [Part 1: Setting Up a Facebook Application](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/Setting-Up-The-Authentication-Integration-with-Facebook#part-1-setting-up-a-facebook-application)
* [Part 2: Setting Up The Sitefinity Facebook Login](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/Setting-Up-The-Authentication-Integration-with-Facebook#part-2-setting-up-the-sitefinity-facebook-login-)
* [Part 3: Testing the setup](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/Setting-Up-The-Authentication-Integration-with-Facebook#part-3-testing-the-setup)

[< Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)

Part 1: Setting Up a Facebook Application
---

1. Navigate to [Facebook developer's page](https://developers.facebook.com/).

1. Click on *Apps*
![Apps link](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/FacebookApp01.png)

1. Create on *Create New App*
![Create New App](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/FacebookApp02.png)

1. Fill the basic settings for the new application and click *Continue*
![Basic app settings](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/FacebookApp03.png)

1. Fill in additional settings for your application
![Additional settings](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/FacebookApp04.png)  
**Write down** the *App ID* and the *App Secret*. Fill the *App Domains* with URLS of your corresponding domains.  
You need to specify that you are going to use the Facebook API from a website and also define the URL from which the API will be referenced. 
When the test is done, you need to disable this Sandbox. Then your application will be available to other users as well. Otherwise your app will be available only for the sandbox test users and other users will not be able to login.  
**Note:** After the user is redirected from your Sitefinity instance to Facebook for authentication, they will be redirected back to Sitefinity. This is done with JavaScript in the web browser, so your application is not required to be accessible/visible outside of your network. 


Part 2: Setting Up The Sitefinity Facebook Login 
---

1. Follow the instructions on the [How to integrate the OauthExternalAuthentication project with your Sitefinity instacne](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/How-to-integrate-the-OauthExternalAuthentication-project-with-your-Sitefinity-instance) page.  
Use the values that you saved on Step #5 of "Setting Up a Facebook Application" above.    
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/OaeSettings.png)

1. Restart your Sitefinity application.

1. Create 2 pages : **Login Page** and **Landing Page**   
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/FacebookApp08.png)

1. Open the **Login page** for editing.

1. Drag and drop the *OAuthLogin* widget:   
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/FacebookApp09.png)

1. Edit the properties of the widget and select the landing page to point the previously created Landing page.  
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/FacebookApp10.png)

1. Click *Save* and then *Publish*, to publish the page.

1. Open **Landing page** and place the *Profile* widget on it  
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/FacebookApp11.png)

1. Publish the page.

Part 3: Testing the setup
---

1. Open the **Login Page**.  
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/LoginForm.png)

1. Click on the *Facebook* link. You will be redirected to Facebook.  
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/FacebookApp13.png)

1. Click Okay.

1. If you haven't logged in to this web application before, you will be redirected to the landing page.  
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/FacebookApp14.png)


[< Back home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)