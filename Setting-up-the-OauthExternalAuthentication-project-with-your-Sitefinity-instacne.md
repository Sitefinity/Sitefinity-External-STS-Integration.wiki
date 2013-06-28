To use the OauthExternalAuthentication:

1. Add the project OauthExternalAuthentication.csproj to your solution next to the SitefinityWebApp project.

1. In order to ensure version consistency with your Sitefinity instance, add references to the following assemblies from your website's bin folder:  
Telerik.Sitefinity  
Telerik.Sitefinity.Model  
Telerik.OpenAccess

1. Using NuGet Packages manager (right-click the project in the Solution Explorer and select "Manage NuGetPackages..."), add the following packages to your project:   
![](http://img11.imageshack.us/img11/1323/c86j.png)  
[DotNetOpenAuth.AspNet](http://nuget.org/packages/DotNetOpenAuth.AspNet/)   
[Microsoft.AspNet.Membership.OpenAuth](http://nuget.org/packages/Microsoft.AspNet.Membership.OpenAuth/)  
  

1. Add a reference to the OauthExternalAuthentication to your SitefinityWebApp project and rebuild the entire solution.

[< Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)