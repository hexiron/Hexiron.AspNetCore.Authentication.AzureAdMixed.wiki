# 1. Make sure you have an existing Azure AD B2C tenant

- Go to your Azure portal -> All services --> search for 'Azure AD B2C'
- Create your Azure AD B2C tenant

# 2. Go to your Azure AD B2C tenant
Once you Azure AD B2C tenant is created, you will be able to select another directory in the top right corner of the Azure portal under "Directory and subscription".  
This directory is an Azure Active directory but with Azure AD B2C activated.

- Go to services and select Azure Active Directory
- Select properties and rename this active directory so it is easily visible for you that this is the B2C directory

# 3. Create your first B2C Application

- Go to services and select Azure AD B2C
- Select 'Applications'
- Create a new application but add 'B2C' in the name. This will be helpful in a later phase if you want to combine Azure AD and Azure AD B2C.
- The application id of the new application is the "ClientId"

# 4. Create a signin/signup policy

- Go to services and select Azure AD B2C
- Select Sign-up or sign-in policies
- Add a new one
- Give it a name and select the identity providers (ex: Email signup)
- Select the sign-up attributes. While signing up, the user needs to fill in these attributes
- Select application claims. These claims will be sent to the application in the JWT token
- If you want custom UI, click on Page UI customization 
- Click 'create'
- Under 'Sign-up or sign-in policies' you will notice a new policy. The create name is important for your appsettings

# 5. Create a password reset policy
Same as step 4 but this policy will be activated once the user wants to reset his password

# 6. Create your AspNetCore application

- See [UiSample](https://github.com/hexiron/Hexiron.AspNetCore.Authentication.AzureAdMixed/tree/master/samples/Hexiron.AspNetCore.Authentication.UiSample)
- Fill in your Appsettings.json file
    - ClientId is the applicaton id of the B2C application
    - tenant:  is the name of the Azure AD B2C. Ends with ....onmicrosoft.com
    - defaultpolicy: is the policy you want to activate for signing in. Add the created name of the 'sign-up sign-in policy' created in step 4
    - ResetPasswordPolicyId: the policy id created in step 5
    - RedirectURI: the url of your application with '/signin-oidc' at the end. oidc stands for OpenID Connect
    - ClientSecret: the clientsecret of the B2C application. Only needed if you want to connect with an Azure AD B2C secured API. (Not in this sample)
    - Scopes: the security scopes the application should have access to.  Only needed if you want to connect with an Azure AD B2C secured API. (Not in this sample)

# 7. Run the UiSample and login