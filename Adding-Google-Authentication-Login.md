The OAuthAuthenticationModule registers now a config section (OAEConfig) in its initialization process. This makes it easy to configure the provider's parameters for Google, Facebook and Amazon external login.

This example tutorial explains how to add Google authentication (which has a built-in support in the [OpenAuth](https://nuget.org/packages/DotNetOpenAuth.AspNet) open-library, which is included in this project) to the login widget:

1. Follow the instructions on the [How to integrate the OauthExternalAuthentication project with your Sitefinity instacne](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/How-to-integrate-the-OauthExternalAuthentication-project-with-your-Sitefinity-instacne) page.

1. Log into Sitefinity's backend with an administrator's account and navigate to *Adminitration* > *Settings* > *Advanced*. Scroll down the tree to *OAE*. To enable Google's login on the sample's widget, check the Enable Google Plus checkbox.

1. Navigate to Login Page and click on the **google** link:  
![](https://a248.e.akamai.net/camo.github.com/aa715c0caf91b55e57baf8655225b6a6c25023a3/687474703a2f2f696d6739302e696d616765736861636b2e75732f696d6739302f313435382f3875762e706e67)   
You will be redirected to google plus.

1. Sign in   
![](http://img560.imageshack.us/img560/7222/signinr.png)

1. Approve, and you will be redirected to the user's profile page.

[< Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)