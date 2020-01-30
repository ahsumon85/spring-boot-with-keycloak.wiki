#  A Quick Guide to Using Keycloak with Spring Boot

## What Is Keycloak?
Keycloak is an open source Identity and Access Management solution targeted towards modern applications and services.

## 1. Prerequisites
To follow along with this tutorial, you will need:

* JDK 8 or JDK 11+
* an IDE
* Gradle 5.5.0+
* Spring Boot 2.1.0+
* Keycloak 8.0.1+

## Downloading and Installing Keycloak
Download Keycloak-3.3.0.Final Standalone server distribution from the official source.

Once we've downloaded the Standalone server distribution, we can unzip and start Keycloak from the terminal:

1. ``unzip keycloak-8.0.1.Final.zip`
1. `cd keycloak-8.0.1.Final/bin`
1. `./standalone.sh/bat -Djboss.socket.binding.port-offset=100``