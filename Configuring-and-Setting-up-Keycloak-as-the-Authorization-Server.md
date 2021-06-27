This article will demonstrate to set up and configure the Keycloak as the Authorization Server in the Windows operating system. The same steps can be followed for Linux and macOS as well.
1. Download the Keycloak from the [Keycloak website](https://www.keycloak.org/downloads). We'll download the Distribution powered by WildFly.
2. Unzip the zip file and browse to \standalone\configuration folder. By default, Keycloak runs in the HTTP port 8080. However, as our Spring Boot application runs in that port, we'll configure the HTTP port 9999 for the Keycloak server. Open the stanalone.xml file and perform the following edit:
```xml

        <socket-binding name="http" port="${jboss.http.port:8080}"/>
        to
        <socket-binding name="http" port="${jboss.http.port:9999}"/>
``` 
3. Next, browse to the \bin folder and click add-user script. Follow the prompts and add a management user with username root and password as password
4. Open your browser and access HTTP://localhost:9999 and login with username root and password as password
5. Click on Administration Console and you'll land to the Master realm settings. We can configure one or more realms in the Keycloak server. However, in our technique, we'll stick with the Master realm. On the same page, you'll find the [OpenID Endpoint Configuration](http://localhost:9999/auth/realms/master/.well-known/openid-configuration) link. Click the link.
6. It shows the OpenID endpoint URLs:
```json
"issuer": "http://localhost:9999/auth/realms/master",
"authorization_endpoint": "http://localhost:9999/auth/realms/master/protocol/openid-connect/auth",
"token_endpoint": "http://localhost:9999/auth/realms/master/protocol/openid-connect/token",
"introspection_endpoint": "http://localhost:9999/auth/realms/master/protocol/openid-connect/token/introspect",
"userinfo_endpoint": "http://localhost:9999/auth/realms/master/protocol/openid-connect/userinfo",
"end_session_endpoint": "http://localhost:9999/auth/realms/master/protocol/openid-connect/logout",
"jwks_uri": "http://localhost:9999/auth/realms/master/protocol/openid-connect/certs",
"check_session_iframe": "http://localhost:9999/auth/realms/master/protocol/openid-connect/login-status-iframe.html",
``` 