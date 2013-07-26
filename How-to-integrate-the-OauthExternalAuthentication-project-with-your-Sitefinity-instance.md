> [Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki) / How to integrate the OauthExternalAuthentication project with your Sitefinity instance

To use the OauthExternalAuthentication:

1. Add the project OauthExternalAuthentication.csproj to your solution next to the SitefinityWebApp project.

1. In order to ensure version consistency with your Sitefinity instance, add references to the following assemblies from your website's bin folder:  
Telerik.Sitefinity  
Telerik.Sitefinity.Model  
Telerik.Sitefinity.Utilities   
Telerik.OpenAccess

1. First make sure your solution is saved.  
Using NuGet Packages manager (right-click the project in the Solution Explorer and select "Manage NuGetPackages..."), add the following packages to your project (the NuGet packages should be added to **both projects:** OauthExternalAuthentication and SitefinityWebApp):   
[DotNetOpenAuth.AspNet](http://nuget.org/packages/DotNetOpenAuth.AspNet/)   
[Microsoft.AspNet.Membership.OpenAuth](http://nuget.org/packages/Microsoft.AspNet.Membership.OpenAuth/)   
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/ManagePackages.png)  
  
1. Add a reference to the OauthExternalAuthentication to your SitefinityWebApp project and rebuild the entire solution.

1. On Sitefinity's backend and navigate to *Administration* > *Modules and Services*  
![Modules and Services](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/AdminModulesServs1.png)

1. Click *Install a module*  
![Install a module](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/AdminModulesServs2.png)

1. Fill the form as shown below, and click Save:  
**Name:** OauthExternalAuthentication  
**Type:** OauthExternalAuthentication.OAuthAuthenticationModule, OauthExternalAuthentication  
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/FacebookApp07.png)

1. The OAuthAuthenticationModule registers now a config section (OAEConfig) in its initialization process. This makes it easy to configure the provider's parameters.  
  
 In order to set a Facebook application and obtain a relevant ID and secret key, follow the instructions on the [Setting Up The Authentication Integration with Facebook](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki/Setting-Up-The-Authentication-Integration-with-Facebook/) page.     

 Log into Sitefinity's backend with an administrator's account and navigate to *Adminitration* > *Settings* > *Advanced*. Scroll down the tree to *OAE* and fill the relevant parameters:   
To enable Facebook's login on the sample's widget, fill in your application ID and secret key in their respective fields.  
To enable Google's login on the sample's widget, check the *Enable Google Plus* checkbox.  
To enable Amazon's login on the sample's widget, fill in your application ID and secret key in their respective fields.
![](https://raw.github.com/Sitefinity/Sitefinity-External-STS-Integration/master/DocumentationImages/OaeSettings.png)


[< Back home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)