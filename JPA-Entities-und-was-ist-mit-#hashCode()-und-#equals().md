# JPA Entities und was ist mit #hashCode und #equals=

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

## Variante 1. Die Struberg-Methode.

Struberg hat seinen eigenen [Blog](https://struberg.wordpress.com/). Allein
der ist schon empfehlenswert. Der für mich interessante Artikel findet sich
[hier](https://struberg.wordpress.com/2016/10/15/tostring-equals-and-hashcode-in-jpa-entities).
Die sogenannte Struberg Variante empfiehlt, auf `#equals()` und `#hashCode` zu
verzichten. Hauptgrund: Die anderen Varianten (die ich später aufzähle) sind
kompliziert und fehleranfällig. Zu dem stellt sich die Frage, benötige
ich überhaupt eine spezielle `#hashCode()` Methode für meine Entity?

Was man auf gar keinen Fall machen sollte (da sind sich alle 3 Protagonisten einig):
Keine equals/hashCode Berechnung über alle Eigenschaften einer Entity. D.h.
vor allem keine Verwendung von EqualsBuilder (https://commons.apache.org/proper/commons-lang/apidocs/org/apache/commons/lang3/builder/EqualsBuilder.html)
oder den bekannten Codehelfer aus unseren IDEs (Generate equals and hashCode).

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
