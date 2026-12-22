# Ingesting the data

- Download the data set from 'data/source/data.txt'

- create the docker container > mcr.microsoft.com/mssql/server:2022-latest

# Docker setup

-  Docker Desktop – to run the SQL Server container.
-  Microsoft SQL Server Docker image is the actual database engine.

```
docker run \
  -e "ACCEPT_EULA=Y" \
  -e "MSSQL_SA_PASSWORD=yourpassword" \
  -p 1433:1433 \
  --name legacy-mssql \
  -v mssql_data:/var/opt/mssql \
  -d mcr.microsoft.com/mssql/server:2022-latest
```


# SQL Server (mssql) extension setup in vscode

Open VS Code:
1. Go to Extensions.
2. Search for SQL Server (mssql).
3. Install the extension published by Microsoft.
4. Open the SQL Server connection panel.
5. Select Add Connection.

```
Follow these setup while creating the adding the connection
  Use these credentials:
  Configuration	Value
  Server	localhost
  Port	1433
  Authentication	SQL Login
  Username	sa
  Password	Your Docker password
  Database	master
  Encrypt	Optional
  Trust Server Certificate	Enabled

```

- This extension is your SQL client. You don't need to install a separate database administration application.

