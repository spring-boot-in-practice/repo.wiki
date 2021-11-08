In this section, we'll provide the steps to register your application with Google to use the Google OAuth2. You need your Gmail ID to proceed with this set-up.

1. Head over to the [Google Developer Conosle](https://console.developers.google.com/) and Sign In with your Gmail ID
2. Next, create a project by clicking on the New Project button and providing the required details. 

![CreateProject.png](https://github.com/spring-boot-in-practice/repo/blob/main/ch06/wiki/GoogleOAuth2/01CreateProject.png)

3. Next, Click on **OAuth consent screen** in the left menu and select the app type:
![SelectAppType](https://github.com/spring-boot-in-practice/repo/blob/main/ch06/wiki/GoogleOAuth2/02SelectAppType.png)

4. Provide your application details:
![AppDetails](https://github.com/spring-boot-in-practice/repo/blob/main/ch06/wiki/GoogleOAuth2/03AppDetails.png)
5. Click on the `Credentials` in the left side menu and then click on **Create Credentials** and Select **OAuth client ID**

![OAuthClientID](https://github.com/spring-boot-in-practice/repo/blob/main/ch06/wiki/GoogleOAuth2/05OAuthClientID.png)
6. Select **Web application**:

![WebApplication](https://github.com/spring-boot-in-practice/repo/blob/main/ch06/wiki/GoogleOAuth2/06WebApplication.png)
7. Provide Web Application Details:

![AppDetails](https://github.com/spring-boot-in-practice/repo/blob/main/ch06/wiki/GoogleOAuth2/07AppDetails2a.png)
8. Provide the redirect URL. It must be the following _https://localhost:8443/login/oauth2/code/google_ as we are using HTTPS:

![Set Redirect URI](https://github.com/spring-boot-in-practice/repo/blob/main/ch06/wiki/GoogleOAuth2/07AppDetails2b.png)
9. Copy the Client ID and Secret:

![OAuthClinetIDAndSecret](https://github.com/spring-boot-in-practice/repo/blob/main/ch06/wiki/GoogleOAuth2/08COAuthClinetIDAndSecret.png)

You can use the Client ID and Secret in your application. Note that you keep the Secret in a safe place and should never expose it to anyone.