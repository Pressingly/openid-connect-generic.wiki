# IDP Reference Resources
* https://www.keycloak.org/docs/latest/server_admin/#assembly-managing-clients_server_administration_guide
* https://www.keycloak.org/docs/latest/server_admin/#_oidc_clients
* https://www.keycloak.org/docs/latest/securing_apps/index.html#other-openid-connect-libraries
* https://apisix.apache.org/blog/2021/12/10/integrate-keycloak-auth-in-apisix/

# Overview

The settings outline in this guide are a starting point reference of a known working Keycloak OpenID Connect Client configuration for the OpenID Connect Generic plugin. As will all Identity Providers many other configuration options within the platform could effect how these settings work. This setup was performed using the Keycloak on Docker setup with a basic setup and creating a new realm, not using the default `Master` realm.

# OpenID Connect Client Creation