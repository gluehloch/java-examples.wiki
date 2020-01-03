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

Im nächsten Schritt lege ich mir einen Benutzer 'tomcat' an. In einigen
Tutorials wird empfohlen einen User ohne Login-Rechte angzulegen. Das ist
unter Sicherheitsaspekten vermutlich sinnvoll. Ich finde es allerdings
praktisch, wenn ich mich direkt unter dem User einloggen kann. Der Raspi
läuft bei mir nur im lokalen Netz.
```
sudo adduser tomcat
```

Meine benötigten Tools installiere ich unter dem Verzeichnis `/opt/devtools/`.
Dazu gibt es für jedes Tool ein separatest Unterverzeichnis.
```
sudo mkdir /opt/devtools
sudo mkdir /opt/devtools/java
sudo mkdir /opt/devtools/maven
sudo mkdir /opt/devtools/node
sudo mkdir /opt/devtools/groovy
sudo mkdir /opt/devtools/ant
```
Die Tools hole ich mir mittels `wget`.  Also z.B.
```
cd /opt/devtools/maven
sudo wget http://mirror.netcologne.de/apache.org/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz
```
Im Anschluss entpacken
```
tar -xvf apache-maven-3.6.3-bin.tar.gz
```
und einen symbolischen Link anlegen, der auf die latest Version verweist.
```
sudo ln -s /opt/devtools/maven/maven-3.6.1 /opt/devtools/maven/latest
```
