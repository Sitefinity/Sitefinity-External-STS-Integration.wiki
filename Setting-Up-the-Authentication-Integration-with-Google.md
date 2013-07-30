>  [Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki) / Setting Up the Authentication Integration with Google

The OAuthAuthenticationModule registers now a config section (OAEConfig) in its initialization process. This makes it easy to configure the provider's parameters for Google, Facebook and Amazon external login.

This example tutorial explains how to add Google authentication (which has a built-in support in the [OpenAuth](https://nuget.org/packages/DotNetOpenAuth.AspNet) open-library, which is included in this project) to the login widget:

1. Follow the instructions on the [How to integrate the OauthExternalAuthentication project with your Sitefinity instacne](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/How-to-integrate-the-OauthExternalAuthentication-project-with-your-Sitefinity-instacne) page.

1. Log into Sitefinity's backend with an administrator's account and navigate to *Adminitration* > *Settings* > *Advanced*. Scroll down the tree to *OAE*. To enable Google's login on the sample's widget, check the Enable Google Plus checkbox.

1. Navigate to **Login Page** and click on the *google* link:  
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/LoginForm.png)   
You will be redirected to Google Plus.

1. Restart your Sitefinity application.

1. Sign in   
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/GoogleLink2.png)

1. Approve, and you will be redirected to the user's profile page.

[< Back home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)