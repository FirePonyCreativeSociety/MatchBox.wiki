# Introduction
MatchBox is available on Docker Hub and is meant to be installed using Docker.
Written in C# on top of .NET Core 3.1, MatchBox should be able to run on both Windows and Linux.

## Docker Hub
The repository of MatchBox is [here](https://hub.docker.com/repository/docker/afederici1975/matchbox).

To download it, use the command line 'docker pull afederici1975/matchbox:latest'

## Configuration options

The following environment variables control many options of MatchBox.

### Database
ConnectionStrings:MatchBox

### JWT
MatchBoxSettings:Jwt:IssuerSigningKey

### Password


### User

| Variable | Description |
| ------------- |-------------|
| MatchBoxSettings:User:MaxFailedAccessAttempts|Sets the number of failed access attempts allowed before a user is locked out. Defaults to 3.|
| MatchBoxSettings:User:LockoutDurationInMinutes| Sets the number of minutes a user is locked out for when a lockout occurs. Defaults to 5 minutes.|
| MatchBoxSettings:User:AllowedUserNameCharacters |  Gets or sets the list of allowed characters in the username used to validate user names. Defaults to 'abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-._@+' |








