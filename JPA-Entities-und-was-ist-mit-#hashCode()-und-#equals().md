# JPA Entities und was ist mit #hashCode und #equals()

Wer hat nicht mit seinen Kollegen über die 'korrekte' Implementierung
von #hashCode und #equals diskutiert? Ich auf jeden Fall. Hier meine
Zusammenfassung. Zum Glück haben die Größen der JPA Welt bereits
viele Gedanken vorgetragen. Ich sammle diese mal.

## Grundlagen

Zunächst die Grundlagen: Welche Bedingungen stellt Java an #hachCode() und #equals()?
Da wären:
  1. reflexiv: Für alle x gilt: `x.equals(x)` liefert immer true zurück.
  2. symmetrisch: Für alle x,y gilt: `x.equals(y) == y.equals(x)`
  3. transitiv: Für alle x,y,z gilt: `x.equals(y)` und `y.equals(z)`
     dann gilt `x.equals(z)`
  4. konsistent: Das Ergebnis von `#hashCode()` und `#equals()` muss
     während der gesamten Lebensdauer
     eines Objekts gleich sein. Konsistenz kann eigentlich nur für
     unveränderliche Objekte gelten. Oder sagen wir mal so: Es wäre
     vermutlich ganz praktisch.
     Allerdings gibt es hier Tricks. Wie z.B. das die Methode `#hashCode()` eine
     Konstante zurückliefert. Oder das sich der HashCode nur aus den
     fachlichen Schlüsseln zusammensetzt.

Das sollte als Einführung reichen. In der JPA Community habe ich 3 Stilrichtungen
gefunden, die praktikabel erscheinen. Jede mit gewissen Vor- und Nachteilen. Meine
persönliche Präferenz, um das mal vorweg zu nehmen, ist die, die den
wenigsten Code erzeugt.

## Konsens oder 'no-go'

Die drei Experten (Gavin King, Vlad Mihalcea, Mark Struberg) sind sich in einer Sache
einig. Habe ich eine JPA Entity sollte ich auf gar keinen Fall `#equals()` und
`#hashCode()` über alle Eigenschaften der Entity ermitteln. Denn wenn ich das tue,
was hätte das für die geforderte Eigenschaft 'konsistent' zur Folge? Genau. Die Entity müsste
unveränderlich sein. D.h. die Code-Generatoren der bekannten IDEs und die
Klassen `EqualsBuilder` oder `HashCodeBuilder` aus [Apache Commons](https://commons.apache.org/proper/commons-lang/apidocs/org/apache/commons/lang3/builder/EqualsBuilder.html) sind tabu.

## Variante 1. Die Struberg-Methode | Die Nicht-Impelentierung.

Struberg hat einen eigenen [Blog](https://struberg.wordpress.com/). Allein
der ist schon empfehlenswert. Der für mich interessante Artikel findet sich
[hier](https://struberg.wordpress.com/2016/10/15/tostring-equals-and-hashcode-in-jpa-entities).
Die sogenannte Struberg Variante empfiehlt, auf `#equals()` und `#hashCode` zu
verzichten. Hauptgrund: Die anderen Varianten (die ich später aufzähle) sind
kompliziert und fehleranfällig. Zu dem stellt sich die Frage, benötige
ich überhaupt eine spezielle `#hashCode()` Methode für meine Entity?
I.d.R wird dann angeführt, dass die Entities in einem `Set` gespeichert
werden. Also z.B.
```
@OneToMany 
private Set others;
```
Aber selbst hier ist die Defaut-Implementierung aus `Object` absolut ausreichend.
Das wird durch zwei Annahmen untermauert. Das erste Argument: Der EntityManager
selbst sorgt für die Eindeutigkeit der Objekte im `Set`. Das zweite Argument,
in dem Artikel nicht aufgeführt, aber dennoch interessant: Die Datenbank selbst
sorgt mit Unique-Constraints dafür, dass die Elemente im `Set` eindeutig sind.
Allerdings richtig ist der Einwand, dass in diesem Fall das `Set` nicht mehr
selbst in der Lage ist, doppelte Objekte zu erkennen. Aber vielleicht ist in diesem
Fall die Validierung in der Geschäftslogik zu lückenhaft?

Wichtig: Das abwägen von Aufwand und Nutzen. Als 'so-wenig-Code-wie-möglich'
Liebhaber bin ich auf alle Fälle ein Fan dieser Variante.

## Variante 2. Hibernate Dokumentation | Der fachliche Schlüssel

In der [Hibernate Dokumentation](http://docs.jboss.org/hibernate/orm/5.3/userguide/html_single/Hibernate_User_Guide.html#mapping-model-pojo-equalshashcode)
findet sich die Variante 2. Eine Empfehlung lautet aber auch hier,
eventuell auf die Implementierung von `#hashCode()` und `#equals()` zu verzichten.
Will oder kann man das nicht, sollte man den natürlichen Schlüssel der Entity bei der
Gestaltung verwenden. Erwähnt wird ebenso, wie bei Struberg oben, dass der 
EntityManager oder die Session dafür sorgt, dass gleiche Objekte nur einmal
instanziert werden. Das Problem kann nur dann auftreten, wenn gleiche Objekte
über verschiedene Sessions aus der Datenbank gelesen werden. In diesem Fall
würde das `#equals()`, `#hashCode()` aus `Object` zu kurz greifen. Doch
man muss sich die Frage stellen, habe ich so eine Situation in meiner Anwendung?

In der Dokumentation findet sich der Hinweis, dass das heranziehen allein
der `ID` aus der Entity i.d.R. nicht ausreicht. Bei Neuinstanzierung einer
Entity ist diese Eigenschaft nicht gesetzt und wird erst nach einem `flush`
oder `commit` der Session in der Entity gesetzt. Damit hätten wir ebenfalls
eine Verletzung der Konsistenz. Also bleibt nur der natürliche oder
fachliche Schlüssel, der sich nicht ändert und von Anfang an bekannt ist.
In dem Beispiel ist es die ISBN eines Buches. Ich verzichte darauf, dass
Beispiel hier wiederzugeben. Der interessierte folgt einfach dem
[Link](http://docs.jboss.org/hibernate/orm/5.3/userguide/html_single/Hibernate_User_Guide.html#mapping-model-pojo-equalshashcode).


## Variante 3. Die Vlad-Methode

Vlad ist der Meinung, dass man `#hashCode()` und `#equals()` in jedem Fall
implementieren sollte. Er hat für Entities einen sehr guten Test geschrieben,
der beweist, dass die Implementierung korrekt ist. Siehe dafür in seinem
[GitHub](https://github.com/vladmihalcea/high-performance-java-persistence)
Account oder direkt in der
[Klasse AbstractEqualityCheckTest.java](https://github.com/vladmihalcea/high-performance-java-persistence/blob/master/core/src/test/java/com/vladmihalcea/book/hpjp/hibernate/equality/AbstractEqualityCheckTest.java#L55).
Ohne korrekte `#hashCode()` und `#equals()` Implementierung würde dieser
Test einen Fehler reporten.

# TODO

Entweder: gar nicht, nur über die fachlichen Schlüssel, oder nur den technischen
Schlüssel. Eine Mischung aus fachlichem und technischem Schlüssel, je nach
Persistenzzustand (detach, attach, persistent [Was gibt es noch? Ist das so richtig?]
sollte vermieden werden (Probleme mit hashCode nach einfügen in ein Set).

Empfehlung:
  (1) IF you like to write a equals() method then compare the ids with a
      fallback on instance equality. And have the hashCode() always return
      zero as shown in Vlad’s blog

      => Vergleich über den technischen Schlüssel (was auch der fachliche
        Schlüssel sein kann), falls dieser nicht gesetzt ist, dann der
        Vergleich über die Objekt-Instanz.

      // TODO Code verifizieren
      public boolean equals(Object object) {
          if (object == null) return false;
          if (object == null || this.getClass() != object.getClass()) then false;
          if (id == null) {
              return this == object;
          } else {
              Entity entity = (Entity) object;
              return this == object;
          }
      }

  (2) Another way is to generated a UUID in the constructor or the getId()
      method. But this is pretty performance intense and also not very nice
      to handle on the DB side (large Strings as PK consume a lot more storage
      in the indexes on disk and in memory)


(2) Vlad (Hibernate)
https://vladmihalcea.com/the-best-way-to-implement-equals-hashcode-and-tostring-with-jpa-and-hibernate/
https://vladmihalcea.com/how-to-implement-equals-and-hashcode-using-the-jpa-entity-identifier/
https://vladmihalcea.com/hibernate-facts-equals-and-hashcode/

Hibernates dirty checking:
https://vladmihalcea.com/the-anatomy-of-hibernate-dirty-checking/

(3) Gavin King (Hibernate)

## Weitere Erkenntnisse

  > So, having a cache is really a great idea, but *please* do not store JPA entities in the cache.
  > At least not as long as they are managed.

  > Der Dirty-Check von Hibernate funktioniert NICHT über die `#equals()` Methode.
  > Hibernate verwaltet ein Duplikat der Entity und fährt über dieses Duplikat einen
  > eigenen Vergleich.
