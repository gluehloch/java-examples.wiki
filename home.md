
# Verschiedenes: Anleitungen, Code-Schnipsel, Links 

Eine lose Sammlung von verschiedenen Notizen zu dem Thema
'Programmieren'.

# Referenzen
* Source Of Readability von [Loup Vaillant](https://loup-vaillant.fr/articles/source-of-readability?utm_source=programmingdigest&utm_medium&utm_campaign=1699)
* Googles Java Bibliothek [Guava](https://github.com/google/guava)
  Hier gibt es einen interessanten Abschnitt über die Nachteile strikter funktionaler Programmierung:
  [Google Guava ](https://github.com/google/guava/wiki/FunctionalExplained)
* [Modern SQL](https://modern-sql.com/)
* [SQL und JSON](https://www.youtube.com/watch?v=W8k9ZCrsphc&t=480s) / JSON Aggregation bei Gruppierung

# Gruppierung

## Java
* Testen von List-Inhalten mit [Assertj](assertj-list-assertion).
* WireMock
### Adam Bien
* [Adam Bien Blog](https://adam-bien.com/)
* [Vortrag auf der Java One 2025](https://www.youtube.com/watch?v=J1YH_GsS-e0)

## JPA / Hibernate
### Thorben Janssen
* [Blog](https://thorben-janssen.com/tutorials/)
* [Implementing #equals and #hashCode](https://www.youtube.com/watch?v=YoF3RcxbVQ4)
* Ternary Associations: [Modelling Associations between 3 Entities](https://www.youtube.com/watch?v=vCHWem81E5g)
* [Offset Pagination with Spring Data JPA](https://thorben-janssen.com/offset-and-keyset-pagination-with-spring-data-jpa/)

### Vlad Mihalcea
* [Blog](https://vladmihalcea.com/blog/)
  * [JPA #equals und #hashCode](https://vladmihalcea.com/how-to-implement-equals-and-hashcode-using-the-jpa-entity-identifier/)
  * [JUnit und Testdaten aufräumen](https://vladmihalcea.com/clean-up-test-data-spring/)
    ```java
    entityManagerFactory
        .unwrap(SessionFactoryImplementor.class)
        .getSchemaManager()
        .truncateMappedObjects();
    ```

## Web, Frontend
* Spring Boot 4 / Neue Möglichkeiten mit 'RestTestClient'. Siehe Beispiele unter
  [rest-test-client](https://github.com/danvega/rest-test-client) auf GitHub.
* Spring Boot und die Änderungen am 'RequestMatcher':
  [marco.de](https://marco.dev/spring-boot-h2-error) oder
  [Spring Doc 5.8](https://docs.spring.io/spring-security/reference/5.8/migration/servlet/config.html) und
  [Spring Doc (current)](https://docs.spring.io/spring-security/reference/index.html).
  Empfehlenswert sind die Migrationshilfen zwischen den Major Version von Spring.

## Rest
* [Google´s recommandation for resource names](https://google.aip.dev/122)
* [Youtube Spring IO / Top 10 Rest API Design Pitfalls by Victor Rentea](https://www.youtube.com/watch?v=u_5JppAExDs&t=674s)

## SQL
* [SQL, JSON, JSON-ARRAYAGG und JSON-OBJECTAGG](https://www.bennadel.com/blog/4217-goodbye-group-concat-hello-json-arrayagg-and-json-objectagg-in-mysql-5-7-32.htm)

## Javascript / Typescript / Web Frameworks
* [Matt Pocock / Youtube Channel](https://www.youtube.com/watch?v=jEeQC6I8nlY)
* [Web Dev Simplified / Typescript Utility Types](https://blog.webdevsimplified.com/2025-10/typescript-utility-types/)
* [Introduction to signals](https://www.youtube.com/watch?v=SO8lBVWF2Y8)

## Tools

* [The editor of the developer: VI](vi)
* The enhanced [DOS Box](dos-box-enhanced).
* bzw. eine Artikel auf [Windows 11 / Powershell 7 / Terminal](https://medium.com/@eng.fernandosilva/windows-11-windows-terminal-powershell-7-and-oh-my-posh-e1f23dbf5bec). Mein neues Lieblingsthema:
    ```powershell
    oh-my-posh init pwsh --config "C:\Users\andre\AppData\Local\Programs\oh-my-posh\themes\atomic.omp.json" | Invoke-Expression
    ```
* Aktiviert 'Intelli-Sense' für die Powershell:
    ```powershell
    Set-PSReadlineOption -PredictionSource History
    ```
* Eine Sammlung von [Git Alias Vorschlägen](daily-git).
* TODO Nochm mehr Tools...
* ...

### Eclipse
* Heute ein sehr unterschiedliches Laufzeitverhalten einer Spring-Boot-Anwendung beobachtet. Gestartet wurde die Spring-Boot
  Applikation über Eclipse 'Run As' bzw. 'Debug As'. Die 'Debug As' Variante benötigte ein vielfaches der Zeit für den Start
  als die einfache 'Run As' Variante. Nach Deaktivierung aller Breakpoints (es war nur einer in einer DTO Klasse festgelegt,
  die in der Startphase nicht durchlaufen wird) waren beide Varianten 'Run As' und 'Debug As' wieder gleich schnell.

# Musste gesehen haben Links:
* [10 Javascript changes you missed in 2023](https://www.youtube.com/watch?v=ANCm3oG7htM)
* [Java 2025 / best practices](https://www.youtube.com/watch?v=4sjJmKXLnuY)
* [Thorben Janssen / Hibernate vs Spring Data vs jOOQ: Understanding Java Persistence](https://www.youtube.com/watch?v=t4h6l-HlMJ8)
* [Thorben Janssen / Cause of Death: Spring Data JPA](https://www.youtube.com/watch?v=AF9RAgGN5CM)

## Visual Code Extensions
* [YT Themes Recommandations](https://www.youtube.com/watch?v=XrCQgTs1ILE)
* [Open file in a new tab problem](https://vscode.one/new-tab-vscode/)


## Maven 

Die lokalen Maven Settings:

```xml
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

# First Indicators of Overengineering in Your Project 
Link: First Indicators of Overengineering in Your Project [Adam Bien Blog / first indicators of overengineering](https://adambien.blog/roller/abien/entry/first_indicators_of_overengineering_in)
* You start to use terms like "potentially", "in future" or "scalable".
* You spend more time thinking of  "encapsulation", "abstraction" and "decoupling", than the actual problem.
* You believe, that the with amount of frameworks, libraries, and languages (better polyglot projects), the qualitity of the software will improve.
* You are able to replace every single concept, class and layer - but this feature actually cannot be derived from the client's requirements.
* Just looking at the code - you do not understand what happens - you need addtional tools, products and consultants :-) to understand it.
* You hate monolithic structures - so everything is configurable, replacable - of course at runtime. If it becomes too complex, go to point 5.
* You start to implement a generator to tackle the complexity.
* Your configuration file is getting slightly bigger, than your code.
* Your interface is so fluent, that only domain experts understand the code :-)
* The problem with patterns, best practices and idioms is the overuse of a single principle. Regardless what you are considering: overuse of DRY can lead to "fat" layers and classes, overuse of  Separation Of Concerns to many fine grained units, overuse of modularization to jar, plugin or just governance hell. Common sense and the balance between concepts and idioms are the solution- but it's hard to find in real world :-).

# TODOs / Ideensammlung

- [ ] Wie funktioniert das? You read a signal's value by calling its getter function, which allows Angular to track where the signal is used. 
- [ ] Java Generics: `super` vs `extends` (Return vs function parameter). Produce and Consumer.
- [ ] Java Generics: List<? extends Type> / Zuweisung von Listen mit Typen aus der gleichen Vererbungshierarchie.
- [ ] Funktionale Programmierung / Monads / Result
- [ ] Einrichten von GIT für die Powershell (insbesondere GIT Alias für die Powershell).
- [ ] Spring MVC Applikation verpackt in einer Jetty Instanz.
- [ ] SQL und JSON / JSON Aggregation bei GROUP BY Ausdrücken.
- [ ] @Transactional und Exception Handling
- [ ] IAM / Spring oauth2 / Goole  oauth2 / Spring Unterstützung / Keycloak / ...
- [ ] ...

