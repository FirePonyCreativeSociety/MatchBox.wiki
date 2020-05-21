## General

[Swagger Spec](http://updating...104.45.191.255/swagger/3.0.2/swagger.json)

[Swagger Page](http://updating...matchbox-dev3.eastus.azurecontainer.io/swagger)

IP: updating... (Public)

FQDN: updating....eastus.azurecontainer.io

## Docker Hub
The repository of MatchBox is [here](https://hub.docker.com/repository/docker/afederici1975/matchbox).

To download it, use the command line **docker pull afederici1975/matchbox:latest**

To run it, use the command line **docker run -d -p 18080:80 -p 18443:443 afederici1975/matchbox**

To test it go to:

 **http://127.0.0.1:18080/api/Utility**

 **http://127.0.0.1:18080/swagger/index.html** 

**To test login and functions it, you can use any of the following auto-created accounts: AleF, Zac, MrK, Meta, Grins.**
**The default password for all of them is "Pass@1234".**
Use /api/Authentication/Login to enter the information and, upon successful login, you should get a response with the embedded JWT, the user's name and email. 

Once you copied the JWT to the clipboard, click on the Authorize button (top/right) and enter 
"bearer [your JWT]" and click Authorize. 

From this moment on, the JWT will be sent with HTTP calls and you will be able to use APIs of the Users, Groups and Utility endpoints.

## Configuration options

The following environment variables control many options of MatchBox.

### Database

These settings control the type and location of the RDBMS to use to store data.
MatchBox supports SqLite (default) and Microsoft SQL Server (Express or commercial). 

| Variable | Description | Default |
| ------------- |-------------|-------------|
| ConnectionStrings__MatchBox | The connection string to the MatchBox database | Filename=MatchBox.db |

IMPORTANT: By default it creates a local SqLite instance and the relative file inside the container. This means that **the database will be lost if we stop and restart the container**. 

**I am not yet sure how to create external drives in Docker, but if you do, you should have enough control using this option. **

If the connection string is in the form 'Server=host\\instance;Database=name;[Trusted_Connection=True]' it will use the Microsoft SQL server provider. If we want to go this route, we'll need to host a Sql Server express instance somewhere in Docker and setup this value to reach the server.


### Security

These settings control the [JWT](https://jwt.io/) signing key and [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS).

| Variable | Description | Default |
| ------------- |-------------|-------------|
| **MatchBox__Security__AdminKey** | **REQUIRED** Sets and determines the value of the 'AdminKey' HEADER for functions that require it.||
| **MatchBox__Security__JwtIssuerSigningKey** | **REQUIRED** Sets the value to use when signing the JWT.||
| MatchBox__Security__CorsOrigins__0 | The first accepted origin ||
| MatchBox__Security__CorsOrigins__X | The Xth accepted origin ||

### Password

These settings control the rules for passwords.

| Variable | Description | Default |
| ------------- |:-------------|:-------------|
| MatchBox__Password__MinLength | The minimum password length.| 8 |
| MatchBox__Password__RequireLowercase | A lowercase character is required.| false |
| MatchBox__Password__RequireUppercase | An uppercase character is required.| false |
| MatchBox__Password__RequireNonAlphanumeric | A non alphanumeric character is required. | false | 
| MatchBox__Password__RequireDigit | A number is required. | false |

### User

These settings control aspects of user login and lock out.

| Variable | Description | Default |
| ------------- |-------------|-------------|
| MatchBox__User__MaxFailedAccessAttempts| Sets the number of failed access attempts allowed before a user is locked out.| 3 |
| MatchBox__User__LockoutDurationInMinutes| Sets the number of minutes a user is locked out for when a lockout occurs. | 5 |
| MatchBox__User__AllowedUserNameCharacters |  Gets or sets the list of allowed characters in the username used to validate user names. | characters, numbers and '-._@+' |
| **MatchBox__User__DefaultUserClaims** |  A list of claims to be added to users created using the RegisterNewUser() API (e.g. "aud=pyromania;claim2=valueTwo;etc=etc")|  |

### Email

Controls how the Utility service will send emails. You noticed you can send emails via the Utility end point, haven't you?

| Variable | Description | Default |
| ------------- |-------------|-------------|
| MatchBox__Email__From|  | donotreply@devtests.local |
| MatchBox__Email__SmtpServer|  | localhost |
| MatchBox__Email__Port|  | 25 |
| MatchBox__Email__UserName|  | adminuser@devtests.local |
| MatchBox__Email__Password|  | password |
| MatchBox__Email__UseSSL|  |  true |






