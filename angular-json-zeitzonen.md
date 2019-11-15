## Java, Date, Rest und Javascript

.... TODO Überarbeiten ....
Eine beliebte Frage innerhalb einer (Java) REST-Anwendung.
Wie übergebe ich Datum/Uhrzeit oder einen Zeitstempel an das Frontend?
Die Sache ist zu einfach. Man kann nichts falsch machen. Eventuell
die eingestellte Zeitzone könnte für Irritationen sorgen.
* Benötige ich Zeitzonen?
* Als vorformatierten String? Dann eröffnet sich die Frage, welches
  Format soll verwendet werden? Soll gleich das Ausgabeformat verwendet
  werden, wie es der Anwender sieht? Oder eher Javascript freundlich,
  so dass gleich ein Javascript Date erstellt werden kann?
* Als Unix Timestamp in Millisekunden?
*

Für diese Fragen habe ich mir ein Beispielprojekt auf Github angelegt. Zu finden
unter [Springboot Demo](https://github.com/gluehloch/springboot-demo).
Die Anwendung mit
```
git clone git@github.com:gluehloch/springboot-demo.git
```
und
```
mvn clean package
```
bauen. Im Anschluss
das gepackte Jar mit
```
java -jar ./target/restdemo-1.0.jar
```
starten.
Unter der Adresse `http://localhost:8080/demo/ping` findet sich
eine Response mit verschiedenen Datumsformaten wieder.

Die Anwendung verwendet Spring-Boot bzw. das eingebaute Jackson für die
Serialisierung/Deserialisierung von Objekten. Über die `application.properties`
kann das allgemeine Verhalten von Jackson eingestellt werden. Der folgende
Schalter ist dafür z.B. zuständig:
```
spring.jackson.serialization.write_dates_as_timestamps = false
spring.jackson.date-format=yyyy-MM-dd HH:mm:ss
spring.jackson.time-zone=Europe/Berlin
```
In der Anwendung habe ich mich für obige Einstellung entschieden.
Für `java.util.Date` erhält man damit die folgende Ausgabe  
Z.B. `2019-10-17 18:49:10`

Stellt man den Schalter auf true, erhält man eine Ausgabe der UTC Zeit in Millisekunden.

Die nächsten Abschnitte gliedern sich in einen Server und einen Client Teil.

### Server

#### RestController:
Hier ein Auszug aus dem Spring-Boot RestController:
```Java
@RestController
@RequestMapping("/demo")
public class DateTimeController {

    @GetMapping("/ping")
    public PingDateTime ping() {
        PingDateTime pdt = new PingDateTime();
        pdt.setDateTime(new Date());
        return pdt;
    }

}
```

Interessant ist die Klasse PingDateTime. Hier passiert die Magic
(Für die Magic ist [Jackson](https://github.com/FasterXML/jackson) verantwortlich).
Mit der Annotation `@JsonFormat` in der Klasse `DateTimeJson` wird der Serialisierungsprozess gesteuert.
Out-of-the-box funktioniert die Annotation nur mit den Java Datentypen `java.util.Date`
und `java.time.LocalDate` bzw. `java.time.LocalDateTime`. Für den Joda `org.joda.time.DateTime`
Datentyp gibt es auf [GitHub](https://github.com/FasterXML/jackson-datatype-joda) eine
Extension für Jackson.

Fehlt die Annotation, versucht der Serialisierer [Jackson](https://github.com/FasterXML/jackson)
eine Objekt-Dekonstruktion per Reflection. Im Falle von `java.util.Date` werden
die Millisekunden (Unix-Timestamp) zurückgeliefert. In der Spring-Boot Anwendung
wird `dateTimeMillies` formatiert ausgegeben trotz fehlender `@JsonFormat` Angabe.
Das [Joda](https://www.joda.org/joda-time/quickstart.html) DateTime Objekt
erfährt bei der Serialisierung eine detailreiche Dekonstruktion.
*TODO* *Zeitzonen* Als Beispiel für Zeitzonen habe ich einmal 'Europe/Berlin' und 'UTC' gewählt.
"UTC" ist die sogenannte Weltzeit (Coordinated Universal Time). Diese definiert
keine Zeitzonen und gilt einheitlich auf der ganzen Welt. 'UTC' ist im strengen
Sinne keine Zeitzone. Die Parameterbezeichnung 'timezone' für den Typ 'UTC' ist
also nicht ganz korrekt.

Das Datumsangaben ohne Zeitzonen keine gute Idee sind, ist auch der Grund
warum `java.util.Date` durch `java.time.LocalDateTime` ersetzt werden sollte.

#### JSON Objekt
```Java
public class PingDateTime {

    // -- java.util.Date

    @JsonFormat(
        shape = JsonFormat.Shape.STRING,
        pattern = "dd.MM.yyyy HH:mm",
        locale = "de_DE",
        timezone = "Europe/Berlin")
    private Date dateTimeBerlin;

    @JsonFormat(
        shape = JsonFormat.Shape.STRING,
        pattern = "dd.MM.yyyy HH:mm",
        locale = "de_DE",
        timezone = "UTC")
    private Date dateTimeUTC;

    private Date dateTimeWithoutFormatDefinition;
 
    // -- Joda DateTime

    @JsonFormat(
        shape = JsonFormat.Shape.STRING,
        pattern = "dd.MM.yyyy HH:mm",
        locale = "de_DE",
        timezone = "Europe/Berlin")
    private DateTime jodaDateTimeBerlin;

    // -- java.time.LocalDateTime

    @JsonFormat(
        shape = JsonFormat.Shape.STRING,
        pattern = "dd.MM.yyyy HH:mm",
        locale = "de_DE",
        timezone = "UTC")
    private LocalDateTime localDateTimeUTC;

    @JsonFormat(
        shape = JsonFormat.Shape.STRING,
        pattern = "dd.MM.yyyy HH:mm",
        locale = "de_DE",
        timezone = "Europe/Berlin")
    private LocalDateTime localDateTimeBerlin;

    // getter and setter ...

    /**
     * Initialisierung.
     */
    public void setDateTime(Date dateTime) {
        this.dateTimeUTC = dateTime;
        this.dateTimeBerlin = dateTime;
        this.dateTimeWithoutFormatDefinition = dateTime;
        this.localDateTimeUTC =
            dateTime.toInstant().atZone(ZoneId.of("UTC")).toLocalDateTime();
        this.localDateTimeBerlin =
            dateTime.toInstant().atZone(ZoneId.of("Europe/Berlin")).toLocalDateTime();
        this.jodaDateTimeBerlin = DateTime.now();
    }

}
```

In Projektverzeichnis findet sich eine Datei `rest.http`. Wer VisualCode mit dem
[Rest-Plugin](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)
verwendet, kann sich mit Hilfe dieser Datei die Response bequem im Editor anschauen.
Ebenfalls empfehlenswert ist das Tool [httpie](https://httpie.org/). Mit dem
Kommandozeilenaufruf
`http http://localhost:8080/demo/ping` erhält man eine nett formatierte Ausgabe
der Response:

```JSON
HTTP/1.1 200 
Content-Type: application/json;charset=UTF-8
Transfer-Encoding: chunked
Date: Fri, 15 Nov 2019 18:26:13 GMT
Connection: close

{
  "dateTimeBerlin": "15.11.2019 19:26",
  "dateTimeUTC": "15.11.2019 18:26",
  "dateTimeWithoutFormatDefinition": 1573842373004,
  "jodaDateTimeBerlin": "15.11.2019 19:26",
  "localDateTimeUTC": "15.11.2019 18:26",
  "localDateTimeBerlin": "15.11.2019 19:26"
}
```
Mit curl würde das natürlich auch funktionieren.

### Client

```
{{tippModel.round.dateTime | date: 'dd.MM.yyyy HH:mm': '+0000'}}
```


Referenzen:
* [Baeldung Spring Boot JSON Dates](https://www.baeldung.com/spring-boot-formatting-json-dates)
* Internationaler Standard [ISO 8601](https://de.wikipedia.org/wiki/ISO_8601) für Datumsformate und
  Zeitangaben.
* [Unix Zeitstempel](https://www.confirado.de/tools/timestamp-umrechner.html) Also die Zeit in Millisekunden
seit dem 01.01.1970. Das funktioniert bis zum 19.01.2038. Also bereits in weniger als 20 Jahren
werden wir einige Probleme bekommen.
* [Unterschied von UTC zu GMT](https://www.timeanddate.de/zeitzonen/utc-gmt-unterschied)
* Javascript und das Date Objekt: [](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/Date/parse)
