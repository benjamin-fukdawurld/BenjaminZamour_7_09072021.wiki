# Server API Documentation

The serveur API must allow the frontend application to interact with the data using the appropriate business logic.

## The modules

The server API will provide the following modules:

* User
* Admin
* Post

These modules will expose the routes for data interaction.
Each module will be described in the following sections.

## The user module

The user module must allow a user to sign up, to sign in, to log out, to delete his account and to edit his personal information.

All routes of this module use the `/user` prefix (i.e. if a route of user module has the following route: 'sign' it will be accessible at /user/sign.

### Sign up

The sign up procedure will be accessible using post within the `sign` route of the user module. To sign up a user must provide:
* An user name
* An email
* A strong password

If the user name or the email is already in use the server respond with an error code.

If the password is not valid the server respond with an error code and the list of the rules the password did not pass.

## Sign in

The sign in procedure will be accessible using post within the `login` route of the user module. To sign in a user must provide:
* An user name or an email
* A strong password

If the user name, the email or the password is invalid the server respond with an error code and a message saying, user name/email or password are invalid.