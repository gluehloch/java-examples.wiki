# HowTo: Wie man in einen gedockerten Tomcat deployt

## Image auswählen
```bash
docker pull tomcat:10.0.4-jdk16-openjdk-buster
```
Eine Auswahl findet sich unter [Docker Tomcat Images](https://hub.docker.com/_/tomcat).

## Container starten
Das folgende Kommando startet einen neuen Container, öffnet im Anschluss die Shell
im Container, und zertört den Container, wenn dieser geschlossen/verlassen wird:
```bash
docker run -it --rm -p 8888:8080 tomcat:10.0.4-jdk16-openjdk-buster
```
Der Parameter `--rm` ist dafür zuständig, dass der Container nach beeenden entfernt
wird.
