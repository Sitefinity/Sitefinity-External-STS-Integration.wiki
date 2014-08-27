> [Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki) / How to integrate the OauthExternalAuthentication project with your Sitefinity instance

- --
**Note:**  
Due to a number of known issues, it's recommended to run the OauthExternalAuthentication project with Sitefinity under IIS and not under the integrated development server (Cassini).
- --
 
To use the OauthExternalAuthentication:

1. Add the project **OauthExternalAuthentication.csproj** to your solution next to the **SitefinityWebApp** project.

1. In order to ensure version consistency with your Sitefinity instance, add references to the following assemblies from your website's bin folder:
 - Telerik.Sitefinity  
 - Telerik.Sitefinity.Model  
 - Telerik.Sitefinity.Utilities   
 - Telerik.OpenAccess

1. Make sure your compound solution with both projects is saved.  

1. To open the Package Manager Console window, on Visual Studio's *Tools* menu, select *Library Package Manager* > *Package Manager Console*:  
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/NuGet%20PMC%201.png)

1. On the Package Manager Console, select the **OauthExternalAuthentication** project on the *Default project* drop-down.
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/NuGet%20PMC%202.png)      
     
1. Install the [Microsoft.AspNet.Membership.OpenAuth](http://nuget.org/packages/Microsoft.AspNet.Membership.OpenAuth/) package by typing the following command in the *Package Manager Console*:      
```Install-Package Microsoft.AspNet.Membership.OpenAuth```    
  
1. Install the [DotNetOpenAuth.AspNet](http://nuget.org/packages/DotNetOpenAuth.AspNet/) package by typing the following command in the *Package Manager Console*:    
```Install-Package DotNetOpenAuth.AspNet```  

1. Install the [DotNetOpenAuth.GoogleOAuth2](http://www.nuget.org/packages/DotNetOpenAuth.GoogleOAuth2/) package by typing the following command in the *Package Manager Console*:      
```Install-Package DotNetOpenAuth.GoogleOAuth2```    

1.  On the Package Manager Console, switch to the **SitefinityWebApp** project on the *Default project* drop-down.   
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/NuGet%20PMC%207.png)  
  Repeat the installation of all 3 packages (in the same order) by typing the proper ```Install-Package``` commands.

1. Make sure your **SitefinityWebApp** project has a reference to **Newtonsoft.Json**. Particularly if you're running an upgraded project in which the reference has been removed, by following the steps of the [Upgrading your Sitefinity 6.0 project to the latest version](http://www.sitefinity.com/documentation/documentationarticles/upgrading-your-sitefinity-6.0-project-to-the-latest-version) article.  
To add the reference, on the *Package Manager Console* select the **SitefinityWebApp** project (similarly to the previous step) and insall the [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json) package by running the command:   
```Install-Package Newtonsoft.Json```

1. Add a reference to the **OauthExternalAuthentication** to your **SitefinityWebApp** project and build the entire solution.

1. On Sitefinity's backend and navigate to *Administration* > *Modules & Services*  
![Modules and Services](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/AdminModulesServs1.png)

1. Click *Install a module*,   
![Install a module](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/AdminModulesServs2.png)

1. Fill the form as shown below, and click Save:  
**Name:** OauthExternalAuthentication  
**Type:** OauthExternalAuthentication.OAuthAuthenticationModule, OauthExternalAuthentication  
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/FacebookApp07.png)

1. The OAuthAuthenticationModule registers now a config section (OAEConfig) in its initialization process. This makes it easy to configure the provider's parameters.  
  
 In order to set a Facebook application and obtain a relevant ID and secret key, follow the instructions on the [Setting Up The Authentication Integration with Facebook](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/Setting-Up-The-Authentication-Integration-with-Facebook/) page.     

 Log into Sitefinity's backend with an administrator's account and navigate to *Adminitration* > *Settings* > *Advanced*. Scroll down the tree to *OAE* and fill the relevant parameters:   
 - To enable Facebook's login on the sample's widget, fill in your application ID and secret key in their respective fields (For more information about configuring Facebook's login see [Setting up the authentication integration with Facebook](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/Setting-Up-The-Authentication-Integration-with-Facebook)).   
 - To enable Google's login on the sample's widget, check the *Enable Google Plus* checkbox (For more information about configuring Google's login see [Setting up the authentication integration with Google](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/Setting-up-the-authentication-integration-with-Google)).  
 - To enable Amazon's login on the sample's widget, fill in your application ID and secret key in their respective fields (For more information about configuring Amazon's login see [Setting up the authentication integration with Amazon](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/Setting-Up-the-Authentication-Integration-with-Amazon)).
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/OaeSettings.png)


[< Back home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)