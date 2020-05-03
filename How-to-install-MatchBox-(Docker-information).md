# Introduction
MatchBox is available on Docker Hub and is meant to be installed using Docker.
Written in C# on top of .NET Core 3.1, MatchBox should be able to run on both Windows and Linux.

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
"bearer <your JWT>" and click Authorize. 

From this moment on, the JWT will be sent with HTTP calls and you will be able to use APIs of the Users, Groups and Utility endpoints.

# Default users and passwords

The following users 

## Configuration options

The following environment variables control many options of MatchBox.

### Database

These settings control the type and location of the RDBMS to use to store data.
MatchBox supports SqLite (default) and Microsoft SQL Server (Express or commercial). 

| Variable | Description | Default |
| ------------- |-------------|-------------|
| ConnectionStrings:MatchBox | The connection string to the MatchBox database | Filename=MatchBox.db |

IMPORTANT: By default it creates a local SqLite instance and the relative file inside the container. This means that **the database will be lost if we stop and restart the container**. 

**I am not yet sure how to create external drives in Docker, but if you do, you should have enough control using this option. **

If the connection string is in the form 'Server=host\\instance;Database=name;[Trusted_Connection=True]' it will use the Microsoft SQL server provider. If we want to go this route, we'll need to host a Sql Server express instance somewhere in Docker and setup this value to reach the server.


### Security

These settings control the [JWT](https://jwt.io/) signing key and [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS).

| Variable | Description | Default |
| ------------- |-------------|-------------|
| MatchBox:Security:JwtIssuerSigningKey | Sets the security key that is to be used for JWT validation.| hardcoded value |
| MatchBox:Security:CorsOrigins:0 | The first accepted origin | |
| . | | |
| MatchBox:Security:CorsOrigins:X | The Xth accepted origin | |

### Password

These settings control the rules for passwords.

| Variable | Description | Default |
| ------------- |:-------------|:-------------|
| MatchBox:Password:MinLength | The minimum password length.| 8 |
| MatchBox:Password:RequireLowercase | A lowercase character is required.| false |
| MatchBox:Password:RequireUppercase | An uppercase character is required.| false |
| MatchBox:Password:RequireNonAlphanumeric | A non alphanumeric character is required. | false | 
| MatchBox:Password:RequireDigit | A number is required. | false |

### User

These settings control aspects of user login and lock out.

| Variable | Description | Default |
| ------------- |-------------|-------------|
| MatchBox:User:MaxFailedAccessAttempts| Sets the number of failed access attempts allowed before a user is locked out.| 3 |
| MatchBox:User:LockoutDurationInMinutes| Sets the number of minutes a user is locked out for when a lockout occurs. | 5 |
| MatchBox:User:AllowedUserNameCharacters |  Gets or sets the list of allowed characters in the username used to validate user names. | characters, numbers and '-._@+' |

### Email

Controls how the Utility service will send emails. You noticed you can send emails via the Utility end point, haven't you?

| Variable | Description | Default |
| ------------- |-------------|-------------|
| MatchBox:Email:From|  | donotreply@devtests.local |
| MatchBox:Email:SmtpServer|  | localhost |
| MatchBox:Email:Port|  | 25 |
| MatchBox:Email:UserName|  | adminuser@devtests.local |
| MatchBox:Email:Password|  | password |
| MatchBox:Email:UseSSL|  |  true |






