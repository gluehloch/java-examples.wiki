## Angular, JSON und das Zeitzonenproblem

Eine immer wieder kehrende Frage innerhalb einer REST-Anwendung.
Wie übergebe ich Datum und Zeitstempel and das Frontend? Es gibt folgende
Spielarten:
* Als vorformatierter String. Dann eröffnet sich die Frage, welches
  Format soll angewendet. Soll gleich das Ausgabeformat verwendet
  werden? Oder eher Javascript freundlich?
* Als Unix Timestamp in Millisekunden.


Das Beispiel Projekt findet sich auf Github: [Springboot Demo](https://github.com/gluehloch/springboot-demo)

```
public class DateTimeJson {
    @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "dd.MM.yyyy HH:mm", locale = "de_DE", timezone = "Europe/Berlin")
    private Date dateTimeBerlin;

    @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "dd.MM.yyyy HH:mm", locale = "de_DE", timezone = "UTC")
    private Date dateTimeUtc;

    private DateTime jodaDateTime;
    
    private Date dateTimeMillies;

    // getter and setters...
}
```

```
{{tippModel.round.dateTime | date: 'dd.MM.yyyy HH:mm': '+0000'}}
```


Information über den Unix Zeitstempel:
* [Unix Zeitstempel](https://www.confirado.de/tools/timestamp-umrechner.html) Also die Zeit in Millisekunden
seit dem 01.01.1970. Das funktioniert bis zum 19.01.2038. Also bereits in weniger als 20 Jahren
werden wir einige Probleme bekommen.
* [Unterschied von UTC zu GMT](https://www.timeanddate.de/zeitzonen/utc-gmt-unterschied)