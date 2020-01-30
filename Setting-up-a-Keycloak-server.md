After running `./standalone.sh/bat`, Keycloak will be starting its services. Once we see a line containing Keycloak 3.3.0.Final (WildFly Core 3.0.1.Final) started, we'll know its start-up is complete.

Open a browser and visit` http://localhost:8180`. We'll be redirected to `localhost:8180/auth/admin` to create an administrative login

Since it’s the first time that the server runs you will have to create an admin user, so let’s create an admin user with `admin `as username and `admin `for the password
[Creating the Admin Account](https://www.keycloak.org/docs/latest/getting_started/#creating-the-admin-account)

## Creating a Realm
Let's navigate our mouse into the upper left upper corner to discover the “Create a Realm” button: [Creating a Realm and User](https://www.keycloak.org/docs/latest/getting_started/#creating-a-realm-and-user).
We're create realm naming it “`spring-boot-keycloak`“:

## Creating a Client
Now we'll navigate to the Clients page. As we can see in the image below, Keycloak comes with Clients that are already built in:[Creating and Registering the Client](https://www.keycloak.org/docs/latest/getting_started/#creating-and-registering-the-client).
But we need to add a client to our application, so we click “Create”. We'll call the new Client “`keycloak-login`“
In the next screen, for this tutorial, we'll be leaving all the defaults except the “Valid Redirect URIs field”. We'll be redirected to the port 8089: `http://localhost:8089/*`

## Creating a Role and a User
Keycloak uses the Role-Based Access. Therefore, each user must have a role.

We need to navigate to the “`Role`” page.
Then, we add the “`user`” role.
Now we've got a role that can be assigned to users, but there are no users yet. So let's go the “`Users`” page and add one.
We add the user “`ahasan`” and We can now go to the “Credentials” tab. We'll be setting the password to “`ahasan`”.
We navigate to the “Role Mappings” tab. We'll be assigning the user role.