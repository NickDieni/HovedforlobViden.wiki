Migration
1. Add-migration [angiv navn] -context ApplicationDbContext
2. Update-database -context ApplicationDbContext

Certificate Oprettelse 
1. dotnet dev-certs https -ep %USERPROFILE%\.aspnet\https\[Certificat navn].pfx -p [password]

Docker setup 
1. docker build -t [image navn]:[image tag] .

1. docker run -v %USERPROFILE%\.aspnet\https:/https/ -e ASPNETCORE_Kestrel__Certificates__Default__Path=/https/Nick.pfx -e ASPNETCORE_Kestrel__Certificates__Default__Password=Nick@1 -e ASPNETCORE_HTTPS_PORT=7001 -p 7000:80 -p 7001:443 blazorwebapp1:v1 --name blazorapp-container


