# Server API Documentation

The serveur API must allow the frontend application to interact with the data using the appropriate business logic.

## The modules

The server API will provide the following modules:

* Department
* User
* Admin
* Post

These modules will expose the routes for data interaction.
Each module will be described in the following sections.

## The department module

### Get departments

### Get department

### Add department

### Update department

### Delete department

## The user module

The user module must allow an user to sign up, to sign in, to log out, to delete his account and to edit his personal information.

All routes of this module use the `/user` prefix (i.e. if a route of user module has the following route: 'sign' it will be accessible at /user/sign.

### Sign up

The sign up procedure will be accessible using post within the `sign` route of the user module. To sign up an user must provide:
* An user name
* An email
* A strong password

If the user name or the email is already in use the server respond with an error code.

If the password is not valid the server respond with an error code and the list of the rules the password did not pass.

### Sign in

The sign in procedure will be accessible using post within the `login` route of the user module. To sign in an user must provide:
* An user name or an email
* A strong password

If the user name, the email or the password is invalid the server respond with an error code and a message saying, user name/email or password are invalid.

If the connection data are valid the user receive a jwt. This token will be used to identify the user during his session.

### Log out

The logout procedure will be accessible using a get route with the `logout` route of the user module. An user must be logged to log out.
If the user is not logged he will get an error explaining that he is not authorized to access this resource.

The logout procedure will invalidate the jwt of the user.

### Profile edition

The profile edition procedure is accessible using a put request whith the root route of the user module. An user may fill these fields in his profile:
- first name
- last name
- birth date
- job title
- department
- biography

### Users

## The post module

### Get latest posts

### Get post

### Create post

### Edit post

### Delete post

### Upvote post

### Comment post

### Upvote comment
