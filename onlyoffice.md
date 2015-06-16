### Installation

sudo docker run -i -t -d -p 8080:80 --name documentserver onlyoffice/documentserver 

sudo docker run -i -t -d -p 80:80 -p 443:443  --link documentserver:docu onlyoffice/communityserver

#### Einbinden von Onlyoffice


Adressen des Dokumentendienstes

Adressen des Dokumentendienstes gibt die Serveradresse mit den dazu installierten Dokumentendienstes. Ändern Sie bitte in den folgenden Zeilen '<editors-dns-name>'die Serveradresse, den Rest lassen Sie ohne Veränderungen.
die Adresse des Dokumentenbearbeitungsservices
Beispiel: http://<IP:8080>/OfficeWeb/apps/api/documents/api.js
