>  [Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki) / Setting Up the Authentication Integration with Amazon

The OAuthAuthenticationModule registers now a config section (OAEConfig) in its initialization process. This makes it easy to configure the provider's parameters for Google, Facebook and Amazon external login.

This example tutorial explains how to add Amazon authentication (which has a built-in support in the [OpenAuth](https://nuget.org/packages/DotNetOpenAuth.AspNet) open-library, which is included in this project) to the login widget:

1. Follow the instructions on the [How to integrate the OauthExternalAuthentication project with your Sitefinity instacne](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/How-to-integrate-the-OauthExternalAuthentication-project-with-your-Sitefinity-instacne) page.

1. Navigate to [Login with Amazon](http://login.amazon.com/) and sign up for the service with your credentials.

1. Click _Register new application_   
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/RegisterAmazonApp.png)

1. Fill the form
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/RegisterAmazonApp2.png)

1. Modify the Web Settings. The allowed Return URLs should be:   
{your_host_address}/Sitefinity/Authenticate/SWT   
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/RegisterAmazonApp3.png)    

1. Log into Sitefinity's backend with an administrator's account and navigate to *Adminitration* > *Settings* > *Advanced*. Scroll down the tree to *OAE*. To enable Amazon's login on the sample's widget, Fill in your Amazon application ID and secret key.   
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/RegisterAmazonAppOaeSettings.png)

1. Restart your Sitefinity application.

1. Navigate to **Login Page** and click on the *Amazon* link:  
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/LoginForm.png)

1. You will be redirected to Amazon to fill your login credentials.   
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/AmazonLogin.png)

1. Click _Yes, Allow_ to grant Sitefinity access the Amazon application.
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/AmazonAllowAccess.png)

[< Back home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)