# Java Preview Features
Einmal die neuen Textblöcke in Java 13/14 ausprobieren? Oder
vielleicht das Switch-Case mit Strings? Einfach das neue
JDK runterladen, auspacken, Pfade setzen und den richtigen
Schalter bei der Compilierung einschalten!

Hier die Anleitung für Eclipse und Maven. IntelliJ erkennt anhand
der pom.xml (Maven), wie zu Verfahren ist.

## Eclipse
Package-Explorer öffnen, Projekt anwählen, rechts-klick, Properties auswählen oder Package-Explorer öffnen, Projekt
anwählen und Alt-Enter drücken. Den Eintrag 'Java Compiler'
auswählen, 'Enable project specific settings' einschalten
und dann den Eintrag 'Enable preview features for Java X'
aktivieren.

## Maven
Mit Einsatz von Maven wird der Compiler-Schalter
per Konfiguration in der `pom.xml` eingeschaltet:
```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.8.0</version>
    <configuration>
        <compilerArgs>--enable-preview</compilerArgs>
        <encoding>UTF-8</encoding>
        <source>14</source>
        <target>14</target>
    </configuration>
</plugin>
```
## Links
[Java Example Project on GitHub](https://github.com/gluehloch/java-examples)
