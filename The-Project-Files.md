The project contains the following files:

* **OAuthAuthenticationModule.cs** - This is the module file. It's responsible for adding configuration entries, replacing the authentication handler in the object factory and initializing the open authentication providers and registering UI controls.

* **OAuthAuthenticationHttpHandler.cs** - This is the handler which replaces Sitefinity's default authentication handler. It is responsible for handling the logic for authentication to the external provider.

* **OAuthLoginForm.ascx** - This is a template which is added to the original Sitefinity login form. It contains links to the external providers (e.g. Facebook).

* **OAuthLoginForm.cs** - A class which inherits the login form and adds the functionality for external login.

* **OAuthLoginForm.js** - A script which extends the client side functionality for  the login form.

* **oAuthLoginDesigner.cs** - The login form widget designer class.

* **oAuthLoginDesigner.js** - The login form widget designer client-side code.

* **oAuthLoginDesignerTemplate.ascx** - the login form widget designer layout template.

[< Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)