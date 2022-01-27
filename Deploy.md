### Bau der produktionsfähigen App und senden der Dateien an den Server

* Aufbau der Produktionsfähigen Meteor React App kann lokal erfolgen.
* Lege einen neuen Ordner an z.B. yuoshidev
* Gehe in den yUOShi ordner
* führe den meteor-build aus `meteor build ../yuoshidev --mobile-settings=my-settings.json`
* gehe in den `yuoshidev `ordner
* lade die entstandene `tar-datei` auf den server mit `scp -r ./yUOShi.tar.gz jdierker@vm620.rz.uos.de:/home/student/j/jdierker/yuoshi` wobei jdierker durch deine Kennung ersetzt wird. Gebe das Passwort ein.


### Ausführen des Meteor-Builds auf dem Server und die Konfiguration mit NGINX

* Erreichen der ```vm620.rz.uos.de``` durch `ssh -l jdierker vm620.rz.uos.de` wobei jdierker mit der jeweiligen LDAP-Kennung der UOS ersetzt wird
* Gehe zum Ordner * /home/student/j/jdierker/yuoshi und verschaffe dir bei Bedarf die Rechte
* Entpacke den Build `tar xzf ~/yUOShi.tar.gz`
* Verschaffe dir die Rechte über den Build `chown -R yuoshi: .`
* Gehe zu  /yuoshi/bundle/programs/server und führe `npm install --production` aus
* Teile node.js durch die export-befehle die build-konfiguration mit

* Gebe den Port für NGINX frei `export PORT=8080`
* Gebe die Settings frei mit `export SETTINGS="{
  "public": {},
  "private": {
    "studip": {
      "url": "https://vm621.rz.uos.de",
      "apiPath": "/jsonapi.php/v1"
    },
    "oAuth": {
      "studip": {
        "key": "2051600f3cb8662230c1ef0365537367060b9d9b2",
        "secret": "91c8e446c474106753ddd1023cfd3ecf"
      }
    }
  }
}"` wobei die Settings durch die jeweiligen Studip-Settings ersetzt werden (siehe Konfiguration von Stud.IP)

* Teile die mongourl mit `export MONGO_URL=mongodb://localhost:27017/yuoshi`
* Teile die rooturl mit `export ROOT_URL=http://vm620.rz.uos.de`
* Führe die main.js aus mit `node main.js`

> Kompatibilität: Achte darauf, dass die Node- und Meteorversion mit der des lokalem Builds übereinstimmt.

### NGINX Config

* Die NGINX Config liegt in `/etc/nginx/sites-enabled/yuoshi`
* Überschreiben und testen der aktuellen nginx-config `sudo nginx -t`
* Neustart von nginx `sudo service nginx restart` start stop analog
* Es wurde sich an die [Guidelines](https://gist.github.com/LeCoupa/9877434) gehalten 

### Konfiguration von Stud.IP

> In Studip muss die Yuoshi-Applikation angemeldet sein

* Einloggen als root oder admin in die studip-instanz
* Navigiere zu Admin->System->API
* Registriere die yuoshi app um secret und key für die yuoshi-my-settings zu erzeugen
> Die Callback Url muss die richtige https-url von yuoshi sein, damit der redirect beim login gefeuert wird