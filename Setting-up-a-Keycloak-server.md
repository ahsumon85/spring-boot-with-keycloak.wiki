After running `./standalone.sh/bat`, Keycloak will be starting its services. Once we see a line containing Keycloak 3.3.0.Final (WildFly Core 3.0.1.Final) started, we'll know its start-up is complete.

Open a browser and visit` http://localhost:8180`. We'll be redirected to `localhost:8180/auth/admin` to create an administrative login

Since it’s the first time that the server runs you will have to create an admin user, so let’s create an admin user with `admin `as username and `admin `for the password
[Creating the Admin Account](https://www.keycloak.org/docs/latest/getting_started/#creating-the-admin-account)

## Creating a Realm
Let's navigate our mouse into the upper left upper corner to discover the “Create a Realm” button: [Creating a Realm and User](https://www.keycloak.org/docs/latest/getting_started/#creating-a-realm-and-user).
We're create realm naming it “spring-boot-keycloak“: