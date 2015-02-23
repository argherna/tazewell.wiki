## Important

tazewell is meant to be a stand-in for larger systems for development environments only. It is recommended that you avoid deploying tazewell to handle major production duties at this time. Be sure to check with your organization's rules for information privacy before attempting the advice given below.

## Motivation

Let's say your application depends on identity attributes from a system external to your application. Ideally you'd have an instance of this system running locally on your development machine. But [some systems](http://shibboleth.net/) are very heavy to install and have a lot of integration requirements that aren't always convenient and are rendered useless in situations where network connectivity is not available. Further, if your application only requires a small portion of the systems functionality then the time spent installing and configuring it could be better spent bootstrapping a local integration environment that was just "good enough".

## Solution

[Shibboleth](http://shibboleth.net/) and [Apache](https://httpd.apache.org/) along with [mod_jk](https://tomcat.apache.org/connectors-doc/) or [mod_proxy_ajp](http://httpd.apache.org/docs/2.2/mod/mod_proxy_ajp.html) can be configured to expose [user attributes](https://wiki.shibboleth.net/confluence/display/SHIB2/NativeSPAttributeAccess) via the HttpServletRequest object. If the application only needs user attributes, then a localized install of LDAP and tazewell will work well for you.

For this example, assume you've installed a simple [LDAP Server](https://opends.java.net/public/downloads_index.html) listening on port 1389 and populated with a small subset of test data including test users that have passwords. This will allow us to use Tomcat's [JAASRealm](https://tomcat.apache.org/tomcat-7.0-doc/realm-howto.html#JAASRealm) and the JDK's [LdapLoginModule](http://docs.oracle.com/javase/7/docs/jre/api/security/jaas/spec/com/sun/security/auth/module/LdapLoginModule.html).

Deploy `tazewell-x.x.x.jar` to the `lib` directory of Tomcat.

Next, add a `META-INF/context.xml` file to your web application:

```xml
<Context preemptiveAuthentication="true">
    <Realm className="org.apache.catalina.realm.JAASRealm"
      userClassNames="com.sun.security.auth.UserPrincipal"
      configFile="jaas.conf"
      appName="sample"/>
    <Valve className="org.apache.catalina.authenticator.BasicAuthenticator"/>
    <Valve className="com.github.argherna.tazewell.valves.LdapRequestAttributesValve"
      baseDn="ou=sample,dc=example,dc=com"
      bindDn="cn=Your System ID,ou=sample,dc=example,dc=com"
      password="abcd1234"
      ldapUrl="ldap://localhost:1389"
      searchAttribute="your_orgs_attribute" />
</Context>
```

Add a jaas configuration named `sample` to the file `jaas.conf`:
```
sample {
    com.sun.security.auth.module.LdapLoginModule SUFFICIENT
        userProvider="ldap://localhost:1389"
        authIdentity="cn={USERNAME},ou=sample,dc=example,dc=com"
        useSSL=false
        debug=true;
};
```
Add `jaas.conf` to the top of the classpath (for webapps, this is the `WEB-INF/classes` directory).

Configure your web application's `WEB-INF/web.xml` for some kind of authentication (BASIC is fine for development):

```xml
<web-app version="2.5" xmlns="http://java.sun.com/xml/ns/javaee"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd">
  <display-name>Archetype Created Web Application</display-name>

  <servlet>
    <servlet-name>YourServletName</servlet-name>
    <servlet-class>com.example.sample.servlets.YourServlet</servlet-class>
  </servlet>

  <servlet-mapping>
    <servlet-name>YourServletName</servlet-name>
    <url-pattern>/*</url-pattern>
  </servlet-mapping>

  <security-constraint>
    <web-resource-collection>
      <web-resource-name>YourServletName</web-resource-name>
      <url-pattern>/*</url-pattern>
    </web-resource-collection>
    <auth-constraint>
      <role-name>*</role-name>
    </auth-constraint>
  </security-constraint>

  <security-role>
    <role-name>*</role-name>
  </security-role>

  <login-config>
    <auth-method>BASIC</auth-method>
    <realm-name>sample</realm-name>
  </login-config>

</web-app>
```

Note the `realm-name` value is the same as the jaas configuration.

Start your local LDAP server, deploy the application and restart Tomcat if necessary. You will find that the attributes that you need are available via `HttpServletRequest.getAttribute(String)`.
