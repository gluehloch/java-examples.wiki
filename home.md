
# Verschiedenes: Anleitungen, Code-Schnipsel, Links 

Eine lose Sammlung von verschiedenen Notizen zu dem Thema
'Programmieren'.

# Referenzen
* Googles Java Bibliothek [Guava](https://github.com/google/guava)
  Hier gibt es einen interessanten Abschnitt über die Nachteile strikter funktionaler Programmierung:
  [Google Guava ](https://github.com/google/guava/wiki/FunctionalExplained)
* [Modern SQL](https://modern-sql.com/)

# Gruppierung

## Java
* Testen von List-Inhalten mit [Assertj](assertj-list-assertion).
* WireMock

## Web, Frontend
* Spring Boot und die Änderungen am 'RequestMatcher':
  [marco.de](https://marco.dev/spring-boot-h2-error) oder
  [Spring Doc 5.8](https://docs.spring.io/spring-security/reference/5.8/migration/servlet/config.html) und
  [Spring Doc (current)](https://docs.spring.io/spring-security/reference/index.html).
  Empfehlenswert sind die Migrationshilfen zwischen den Major Version von Spring.

## Tools

* [The editor of the developer: VI](vi)
* The enhanced [DOS Box](dos-box-enhanced).
* bzw. eine Artikel auf [Windows 11 / Powershell 7 / Terminal](https://medium.com/@eng.fernandosilva/windows-11-windows-terminal-powershell-7-and-oh-my-posh-e1f23dbf5bec). Mein neues Lieblingsthema:

  ```oh-my-posh init pwsh --config "C:\Users\andre\AppData\Local\Programs\oh-my-posh\themes\atomic.omp.json" | Invoke-Expression```

* Aktiviert 'Intelli-Sense' für die Powershell:

  ```Set-PSReadlineOption -PredictionSource History```

* Eine Sammlung von [Git Alias Vorschlägen](daily-git).
* ...

# Musste gesehen haben Links:
* [10 Javascript changes you missed in 2023](https://www.youtube.com/watch?v=ANCm3oG7htM)

## Visual Code Extensions
* [YT Themes Recommandations](https://www.youtube.com/watch?v=XrCQgTs1ILE)


## Maven 

Die lokalen Maven Settings:

```
<profile>
  <id>mavenGluehlochDe</id>
  <activation>
    <activeByDefault>true</activeByDefault>
  </activation>
  <repositories>
    <repository>
      <id>repositoryMavenGluehlochDe</id>
      <url>https://maven.gluehloch.de/repository</url>
      <layout>default</layout>
      <releases>
        <enabled>true</enabled>
        <checksumPolicy>fail</checksumPolicy>
        <updatePolicy>always</updatePolicy>
      </releases>
      <snapshots>
        <enabled>true</enabled>
        <checksumPolicy>fail</checksumPolicy>
        <updatePolicy>never</updatePolicy>
      </snapshots>
    </repository>
  </repositories>
</profile>
```


# TODOs / Ideensammlung

- [ ] Java Generics: `super` vs `extends` (Return vs function parameter). Produce and Consumer.
- [ ] Funktionale Programmierung / Monads / Result
- [ ] Einrichten von GIT für die Powershell (insbesondere GIT Alias für die Powershell).
- [ ] Spring MVC Applikation verpackt in einer Jetty Instanz.
- [ ] ...
