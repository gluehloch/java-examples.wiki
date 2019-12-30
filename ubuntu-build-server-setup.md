# Build Server aus Raspi 3

Grundlage sind ein Rapsi 3 und ein [Ubuntu Server Image](https://ubuntu.com/download/raspberry-pi).

Einloggen geht initial über ssh mit der Kombination ubuntu/ubuntu.

Als erstes ein Update fahren:

```
sudo apt-get update
sudo apt-get upgrade
```

Das kann eine Weile in Anspruch nehmen. Eventuell werden diese Befehle geblockt, da der Server
bereits selbständig Updates zieht.

Im nächsten Schritt lege ich mir einen Benutzer 'tomcat' an.

```
sudo adduser tomcat
```

Meine benötigten Tools installiere ich unter dem Verzeichnis `/opt/devtools/`.
```
sudo mkdir /opt/devtools
sudo mkdir /opt/devtools/java
sudo mkdir /opt/devtools/maven
sudo mkdir /opt/devtools/node
sudo mkdir /opt/devtools/groovy
sudo mkdir /opt/devtools/ant

