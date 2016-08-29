To auto detect the right stage and the according configuration, the voting application relies on a system environment parameter.
The expected system variable is called: `voting.stage`

If the variable is not present or has an invalid value, the application will not start.

At the moment four different stages are defined:
- `development`  
    Runs on a single MongoDB instance and requires JWT based authorization for the usage of the REST interfaces.
- `development.no.security`  
    Runs on a single MongoDB instance but doesn’t require any authorization for the usage of the REST interfaces.
- `quality.assurance`  
    Runs on a MongoDB replication set as database and requires JWT based authorization for the usage of the REST interfaces.
- `production`  
    Runs on a MongoDB replication set as database and requires JWT based authorization for the usage of the REST interfaces.

The different stages also differ in granularity and handling of log output and strength of preconfigured passwords.

To set the value in Windows, type the following command in the command prompt or PowerShell
`> setx voting.stage development`

Linux and Mac user know how to set an environment variable.

