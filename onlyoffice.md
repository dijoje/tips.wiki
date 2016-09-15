# Installation

Alternativ: [Local server Linux](http://helpcenter.onlyoffice.com/server/linux/document/linux-installation.aspx) 

[Documentserver](https://registry.hub.docker.com/u/onlyoffice/documentserver/)

sudo docker run -i -t -d -p 8080:80 --name documentserver onlyoffice/documentserver 

_(sudo docker run -i -t -d -p 80:80 -p 443:443  --link documentserver:docu onlyoffice/communityserver)_

sudo docker run -i -t --name cserver -h communityserver -d -p 80:80 -p 443:443 -p 5222:5222 -v /opt/onlyoffice/Logs:/var/log/onlyoffice -v /opt/onlyoffice/Data:/var/www/onlyoffice/Data -v /opt/onlyoffice/MySQL:/var/lib/mysql --link documentserver:docu onlyoffice/communityserver


Noch anpassen:

`chown -R usbmux:root /opt/onlyoffice/Data/`

`chown -R messagebus:root /opt/onlyoffice/MySQL/`

`chown -R root:root /opt/onlyoffice/Logs`


_sudo docker exec [container] chown onlyoffice /var/www/onlyoffice/Data_


## Konfigurieren von Onlyoffice

Adressen des Dokumentendienstes

Adressen des Dokumentendienstes gibt die Serveradresse mit den dazu installierten Dokumentendienstes. Ändern Sie bitte in den folgenden Zeilen '<editors-dns-name>'die Serveradresse, den Rest lassen Sie ohne Veränderungen.
die Adresse des Dokumentenbearbeitungsservices. Ebenfalls die drei nachfolgenden Adressen für die weiteren Dienste ändern.
Beispiel: http://<IP:8080>/OfficeWeb/apps/api/documents/api.js

Als DNS-Adresse IP-Adresse verwenden, wenn kein netz-weiter Name bekannt

## Chat
### Pidgin als Desktop-Chatprogramm:
##### Einfach
- Benutzer: Name vor Domain der e-mail Adresse
- Domäne = DNS-Name oder IP
- Passwort und Passwort speichern

##### Erweitert
- Verschlüsselung benutzen wenn verfügbar
- Port 5222, Verbindungsserver: 192.168.1.xxx

##### Proxy
- Proxy: Kein Proxy verwenden

### Smartphone
iphone: Monal --> SSL deaktivieren

### Neustart
sudo docker restart [docker_id i.e.] angry_jang

### Backup
rsync -av /opt/onlyoffice /backup

### backup database
docker exec $CONTAINER_NAME mysqldump -h localhost onlyoffice > $DATE.sql
tar -czf $DATE.tar.gz $DATE.sql
rm $DATE.sql

### Alle Tabellen in Datenbank onlyoffice löschen
`mysql -Nse 'show tables' onlyoffice | while read table; do mysql -e "truncate table $table" onlyoffice; done`

### restore database
docker exec -i $CONTAINER_NAME mysql onlyoffice < $SQL_FILE

# [Migration](https://gist.github.com/n-at/121083995ebc33e56086)

# [Upgrade Version](https://helpcenter.onlyoffice.com/de/server/docker/community/upgrade-docker.aspx)

und [auf github](https://github.com/ONLYOFFICE/Docker-CommunityServer#upgrading-onlyoffice-community-server)

