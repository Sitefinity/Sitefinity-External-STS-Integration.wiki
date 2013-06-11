This example tutorial explains how to add Google authentication ()which has a built-in support in the [OpenAuth](https://nuget.org/packages/DotNetOpenAuth.AspNet) open-library, which is included in this project) to the login widget:

1. Open **OauthAuthenticationModule.cs**

1. Navigate to ```Initialize``` method and add at the bottom:   
  ```csharp
    OpenAuth.AuthenticationClients.AddGoogle();
  ```

1. Open **OauthLoginForm.ascx** and add:
    ```html
  <a id="google" href="javascript:void();"  class="oauthloginprovider">Google</a>
```

1. Navigate to Login Page and click on the **google** link:  
![](http://img62.imageshack.us/img62/7387/gogolelogin.png)   
You will be redirected to google plus.

1. Sign in   
![](http://img560.imageshack.us/img560/7222/signinr.png)

1. Approve, and you will be redirected to profile page.

[< Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)