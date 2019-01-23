Es gibt einen neuen Ansatz zur Lösung der Perstistenz Problematik:

<a href="https://spring.io/projects/spring-data-jdbc">Spring Data JDBC</a>

Der Ansatz orientiert sich weg von schwergewichtigen
Persistenzlösungen wie Hibernate, EclipseLink oder allgemein
von JPA. Im Mittelpunkt steht das sogenannte Aggregat,
eine Idee von Eric Evans, dem Miterfinder des Domain-Driven-Designs.
Die Aggregat Wurzel umfasst verschiedene (Java-) Objekte
oder Entities, die eine gemeinsame fachliche Logik teilen.
Ein weiteres Kennzeichen ist der gemeinsame Lebenszyklus dieser
Entities. Den Einstiegspunkt in das Aggregat nennt man
die Aggregat-Wurzel.

Das Aggregat bildet also einen abgeschlossenen, fachlichen
Objektbaum. Das Repository setzt eine persistente Klammer
um das Aggregat. Die Methoden des Repository nehmen
die Aggregat Wurzel als Objekt entgegen, aktualisieren das Aggregat
gegen die Datenbank oder liefern dieses als Ergebnis von
Finder-Aufrugen zurück. Das Spring Data JBC Repository
besitzt die gleichen Eigenschaften, wie sie aus den Spring Data
bekannt sind. D.h. man definiert ein Interface und Spring
generiert an Hand der Methodensignaturen die passende Implementierung.

In Spring Data JDBC gibt es keine implizite Transaktionsgrenzen.
D.h. der aufrufende Code ist für das sinnvolle setzen von
Commits und Rollbacks zuständig.
