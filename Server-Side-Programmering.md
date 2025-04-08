Add-migration [angiv navn] -context ApplicationDbContext
Update-database -context ApplicationDbContext

dotnet dev-certs https -ep %USERPROFILE%\.aspnet\https\[Certificat navn].pfx -p [password]

docker build -t [image navn]:[image tag] .

docker run -v %USERPROFILE%\.aspnet\https:/https/ -e Nick.pfx -e Nick@1 -p 7000:80 -p 7001:443 blazorwebapp1:v1