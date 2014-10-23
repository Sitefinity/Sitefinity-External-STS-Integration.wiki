>  [Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki) / Setting Up the Authentication Integration with Google

The OAuthAuthenticationModule registers now a config section (OAEConfig) in its initialization process. This makes it easy to configure the provider's parameters for Google, Facebook and Amazon external login.

This example tutorial explains how to add Google authentication (which has a built-in support in the [OpenAuth](https://nuget.org/packages/DotNetOpenAuth.AspNet) open-library, which is included in this project) to the login widget:

1. Follow the instructions on the [How to integrate the OauthExternalAuthentication project with your Sitefinity instacne](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/How-to-integrate-the-OauthExternalAuthentication-project-with-your-Sitefinity-instance) page.

1. Navigate to [Google Developers Console](https://console.developers.google.com "Google Developers Console")  

1. Click the **Create Project** button   
  ![Create Project](https://raw.githubusercontent.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/Google%2001%20-%20Create%20a%20new%20project.png) 

1. Set the project name and ID and click Create   
![](https://raw.githubusercontent.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/Google%2002%20-%20Set%20project%20name%20and%20id.png)  

1. Wait while the project is being created   
![](https://raw.githubusercontent.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/Google%2003%20-%20Wait%20for%20project%20creation.png)  

1. Once created, under **APIs & auth**, click the **Credentials** link.
Click the **Create new Cliend ID** button
![](https://raw.githubusercontent.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/Google%2004-%20Create%20client%20id.png)  

1. In the **Create Cliend ID** popup select the **Web application** radio button.  
In the **AUTHORIZED JAVASCRIPT ORIGINS** field enter the base URL of your Sitefinity instance: ``http://<server>/``      
In the **AUTHORIZED REDIRECT URI** field enter the SWT URL of your Sitefinity instance: ``http://<server>/Sitefinity/Authenticate/SWT``  
![](https://raw.githubusercontent.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/Google%2005%20-%20Set%20client%20id%20properties.png)  

1. The Client ID and Client Secret created for the web application are needed for configuring Google's authentication on the next steps.  
![](https://raw.githubusercontent.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/Google%2006%20-%20Client%20secret%20and%20id.png)   

1. Log into Sitefinity's backend with an administrator's account and navigate to *Adminitration* > *Settings* > *Advanced*. Scroll down the tree to *OAE*.     
![](https://raw.githubusercontent.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/Google%2007-%20new%20OAE%20settings.png)   
From the previous step, Copy the **CLIENT ID** into the **Google Plus Client ID** field and the **CLIENT SECRET** to the **Google Client Secret** field and click **Save Changes**.   

1. Restart your Sitefinity application.

1. Navigate to **Login Page** and click on the *google* link:  
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/LoginForm.png)   
You will be redirected to Google.

1. Sign in and Accept the account creation.   
![](https://raw.githubusercontent.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/Google%2008%20-%20Approve%20login.png)

1. Approve, and you will be redirected to the user's profile page.

[< Back home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)