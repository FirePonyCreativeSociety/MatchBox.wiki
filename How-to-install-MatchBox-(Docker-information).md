# Introduction
MatchBox is available on Docker Hub and is meant to be installed using Docker.
Written in C# on top of .NET Core 3.1, MatchBox should be able to run on both Windows and Linux.

## Docker Hub
The repository of MatchBox is [here](https://hub.docker.com/repository/docker/afederici1975/matchbox).

To download it, use the command line **docker pull afederici1975/matchbox:latest**

To run it, use the command line **docker run -d -p 18080:80 -p 18443:443 afederici1975/matchbox**

To test it, go to **http://127.0.0.1:18080/swagger/index.html**

## Configuration options

The following environment variables control many options of MatchBox.

### Database
ConnectionStrings:MatchBox

### JWT
| Variable | Description |
| ------------- |-------------|
| MatchBoxSettings:Jwt:IssuerSigningKey | Sets the security key that is to be used for signature validation. Defaults to '2BFD74B8X07A1X44A9X8452X5B0FB629E0B69EF1CF7DX89DCX48E3X838DX82B0670483DB1C6727DEX0A46X42F5X9BE8X3248A89772FD'|

### Password
| Variable | Description |
| ------------- |-------------|
| MinLength | The minimum password length. Defaults to 8 |
| RequireLowercase | A lowercase character is required. Defaults to false |
| RequireUppercase | An uppercase character is required. Defaults to false |
| RequireNonAlphanumeric | A non alphanumeric character is required. Defaults to false | |
| RequireDigit | A number is required. Defaults to false | |

### User

| Variable | Description |
| ------------- |-------------|
| MatchBoxSettings:User:MaxFailedAccessAttempts|Sets the number of failed access attempts allowed before a user is locked out. Defaults to 3.|
| MatchBoxSettings:User:LockoutDurationInMinutes| Sets the number of minutes a user is locked out for when a lockout occurs. Defaults to 5 minutes.|
| MatchBoxSettings:User:AllowedUserNameCharacters |  Gets or sets the list of allowed characters in the username used to validate user names. Defaults to 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-._@+' |








