In this article, we'll demonstrate to set up and configure the Keycloak as the Authorization Server.
1. Download the Keycloak from the [Keycloak website](https://www.keycloak.org/downloads). We'll download the Distribution powered by WildFly.
2. Unzip the zip file and browse to \standalone\configuration folder. By default, Keycloak runs in the HTTP port 8080. However, as our Spring Boot application runs in that port, we'll configure the HTTP port 9999 for the Keycloak server. Open the stanalone.xml file and perform the following edit:
```xml

        <socket-binding name="http" port="${jboss.http.port:8080}"/>
        to
        <socket-binding name="http" port="${jboss.http.port:9999}"/>
``` 