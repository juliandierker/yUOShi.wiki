### Bau und Updates des Plugins:
*** Falls keine lokalen Veränderungen am Backend-Adapter vorgenommen wurden braucht dieser nicht erneut verlinkt werden: Es reicht dann:**
* `make clean` `yarn` & `make`
* heraus kommt das Plugin-Zip-File, womit in Studip das Plugin installiert wird

*** Falls lokale Änderungen am Adapter vorgenommen wurden:***
* Gehe in /yuoshi-studip-plugin und führe aus `make clean && yarn yarn link @xyng/yuoshi-backend-adapter-argonauts && yarn link @xyng/yuoshi-backend-adapter-argonauts && yarn link @xyng/yuoshi-backend-adapter && make`
* die Schritte "make clean" "linkAll" und "make" können natürlich auch einzelnd ausgeführt werden


> Der Testdeploy liegt auf `https://vm621.rz.uos.de`

* Der Deploy erfolgt mittels Apache2 und die config liegt auf /etc/apache2/sites-enabled/yUOShi.conf
* Es wurde die Methode symlink gewählt unter /var/www/html/studip
* Das Studip liegt auf /home/student/j/jdierker/4.6