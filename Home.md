#  A Quick Guide to Using Keycloak with Spring Boot

## What Is Keycloak?
Keycloak is an open source Identity and Access Management solution targeted towards modern applications and services.

## 1. Prerequisites
To follow along with this tutorial, you will need:

* JDK 8 or JDK 11+
* an IDE
* Gradle 5.5.0+
* Spring Boot 2.1.0+
* Keycloak 8.0.1

## Downloading and Installing Keycloak
Download [Keycloak-8.0.1.Final Standalone server distribution](https://www.keycloak.org/downloads.html) from the official source.

Once we've downloaded the Standalone server distribution, we can unzip and start Keycloak from the terminal:

`unzip keycloak- 8.0.1.Final.zip`

`cd keycloak- 8.0.1.Final/bin`

`./standalone.sh -Djboss.socket.binding.port-offset=100`

After running ./standalone.sh, Keycloak will be starting its services. Once we see a line containing Keycloak 3.3.0.Final (WildFly Core 3.0.1.Final) started, we'll know its start-up is complete.

Open a browser and visit` http://localhost:8180`. We'll be redirected to `localhost:8180/auth/admin` to create an administrative login
