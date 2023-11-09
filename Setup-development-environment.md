# Setting up the development environment for Epsilon

## 0. Pre requirements.

* Dotnet 6.0 installed
* NodeJS installed
* Pnpm installed
* MariaDB 10.11 database available.  

## 1. Clone repository.

`git clone https://github.com/tpcly/epsilon-lti.git`

## 2. Add appsettings. 

Add the following json to the `Epsilon.Host.WebApi` directory as `appsettings.json`

```json
{
    "Serilog": {
        "Using": [
            "Serilog.Sinks.Console"
        ],
        "MinimumLevel": {
            "Default": "Debug"
        },
        "WriteTo": [
            {
                "Name": "Console",
                "Args": {
                    "theme": "Serilog.Sinks.SystemConsole.Themes.AnsiConsoleTheme::Sixteen, Serilog.Sinks.Console",
                    "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj}{NewLine}{Exception}"
                }
            }
        ]
    },
    "Canvas": {
        "ApiUrl": "https://fhict.instructure.com/api/",
        "OverrideCourseId": 0,
        "OverrideUserId": 0,
        "AccessToken": "2464~"
    },
    "Lti": {
        "TargetUri": "https://localhost:3000",
        "Platforms": [
            {
                "Id": "",
                "Name": "Epsilon",
                "Issuer": "https://canvas.instructure.com",
                "ClientId": "",
                "ClientSecret": "",
                "AccessTokenUrl": "https://canvas-dev.deltafhict.nl/login/oauth2/token",
                "AuthorizeUrl": "https://canvas-dev.deltafhict.nl/api/lti/authorize",
                "JwkSetUrl": "https://canvas-dev.deltafhict.nl/api/lti/security/jwks",
                "KeyId": "2018-05-18T22:33:20Z"
            }
        ],
        "Jwk": ""
    },
    "ConnectionStrings": {
        "Default": "server=localhost;port=3306;user=root;password=not_toor;database=epsilon"
    }
}
```
## 3. Configure `appsettings.json`

* Go to [Canvas profile page](https://fhict.instructure.com/profile/settings). Create a new access token. Fill in the given access token in `Canvas.Accesstoken`
* Go to your personal course and look for the course ID in the url. Fill in the cource id at `Canvas.OverrideCourceId`
* Go to [User id](https://fhict.instructure.com/api/v1/users/self) look for the `id` and fill it in at `Canvas.OverrideUserId`
* Change the connection string where needed


## 4. Database
* execute the command `dotnet ef database update --project Epsilon.Host.WebApi`
* Insert the following [data](https://gist.github.com/NealGeilen/c4ab25f106af667f53650f04196f717d) into the database. 

## 5. Frontend
Within the `Epsilon.Host.Frontend` run the following commands.
* `pnpm i` to install all needed packages, **DO NOT USE NPM**.

Create a file `.env` in the `Epsilon.Host.Frontend` directory add the following line
* `NUXT_API_ENDPOINT=https://localhost:7084`
* `NUXT_REDIRECT_URI=https://localhost:3000`


## 6. Finish
Before starting to use the frontend, make sure that you have validated the API SSL certificates.
This can be done to go to the [API](https://localhost:7084/swagger) in your browser and accept the certificates. 





