# Setting up the development environment for Epsilon

## 0. Pre requirements.

* Dotnet 6.0 installed
* NodeJS installed
* Pnpm installed
* MariaDB 10.11 database available.  

## 1. Clone repository.

`git clone https://github.com/tpcly/epsilon-lti.git`

## 2. Add appsettings. 

Add the following file to the `Epsilon.Host.WebApi` directory. 

`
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
    "CourseId": 0,
    "UserId": 0,
    "AccessToken": ""
  },
  "Lti": {
    "TargetUri": "https://localhost:5173",
    "RedirectUri": "https://localhost:7084/lti/oidc/callback",
    "Jwk": "",
    "Canvas": {
      "ClientId": "",
      "ApiUrl": "https://fhict.instructure.com/api/",
      "ClientSecret": "",
      "AuthorizationEndpoint": "http://canvas.docker/login/oauth2/auth",
      "TokenEndpoint": "http://canvas.docker/login/oauth2/token"
    }
  },
  "ConnectionStrings": {
    "Default": "server=localhost;port=3306;user=root;password=not_toor;database=epsilon"
  }
}
`

## 2. Setup local SSL certs

With in the frontend directory `Epsilon.Host.Frontend` execute the following command while backend is running. 
`pnpm run setup-ssl`




