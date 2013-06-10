Clicking the Facebook link on the login widget is handled with JavaScript: it adds the open authentication provider id to the query string parameters and redirects to the wrapped Sitefinity internal authentication handler. 

The handler checks if the user is authenticated. If the user is not authenticated the handler is redirected to the login form. If the open authentication provider key is present in the query string, this action redirects to the external authentication provider. 

When the external authentication provider authenticates the user it redirects back to the application, and includes the authenticated user token. If the user is authenticated for the first time, a matching user in Sitefinity is created.


[< Home](https://github.com/Sitefinity/Sitefinity-External-STS-Integration/wiki)