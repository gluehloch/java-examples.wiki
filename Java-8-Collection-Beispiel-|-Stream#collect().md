Als Ergänzung zum letzten Blogeintrag heute der Kollege von `Stream#reduce()`: `Stream#collect()`:
In den folgenden Ausführungen versuche ich herauszufinden, wie sich die beiden Methoden voneinander
abgrenzen. D.h. wann sollte ich `#reduce()`, wann besser `#collect()`. Als erstes ein Blick in
die Interface Definition der beiden Methoden.
```java
interface Stream<T> {
    // Die verschiedenen reduce(...) Methoden
    Optional<T> reduce(BinaryOperator<T> accumulator);
              T reduce(T identity, BinaryOperator<T> accumulator);
          <U> U reduce(U identity,
                       BiFunction<U, ? super T, U> accumulator,
                       BinaryOperator<U> combiner);

    // Die verschiedenen collect(...) Methoden
          <U> U collect(Supplier<U> supplier,
                        BiConsumer<U, ? super T> accumulator,
                        BiConsumer<U, U> combiner);
       <R, A> R collect(Collector<? super T, A, R> collector);
}
```
Auf den ersten Blick scheinen sich reduce und collect nicht sonderlich zu unterscheiden.
In der Variante mit den 3 Parametern finden sich die gemeinsamen Parameterbezeichner
`accumulator` und `combiner`.  In der `reduce` Variante ist der `accumulator` eine
`BiFunction` und liefert ein Ergebnis zurück. In der `collect` Variante
wird für den `accumulator` ein `BiConsumer` übergeben. Dieser liefert kein Ergebnis zurück. 

Bei mir drängt sich die Frage auf, wann benutze ich welche Methode. Gibt es dafür eine Regel?
Einen Regelsatz oder zumindest eine Faustformel?
Bei meinem Streifzug durch das Internet konnte ich keine definitiven Regeln finden. Dafür aber
allerhand Beispiele für reduce und collect. Zu erst ein Beispiel für reduce:
```
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
assertThat(numbers.stream().reduce((n, m) -> n + m).get()).isEqualTo(55);
// Falls identity = 0 angenommen werden kann, dann kann man auf die Optional#get() Abfrage verzichten.
assertThat(numbers.stream().reduce(0, (n, m) -> n + m)).isEqualTo(55);
assertThat(numbers.stream().reduce(0, Integer::sum)).isEqualTo(55);
```
Wie würde das mit collect aussehen?
```
assertThat(numbers.stream().collect(Collectors.summingInt(n -> n)).intValue()).isEqualTo(55);
```
Für die collect Methode bietet Java einige nützliche Utilities in `java.util.stream.Collectors` an.
Eine dieser nützlichen Helferlein ist, wie oben gesehen,  z.B. `Collectors#summingXxx()`. Im Vergleich zu
dem reduce Beispiel wirkt die collect-Variante etwas umständlich. Ich würde hier die
reduce Variante vorziehen. Das Ergebnis ist freilich das Gleiche.

Falls man die Sache ausschreibt, und nicht wie Collectors.summingInt() intern mit einem Array
arbeitet, dann sieht die Sache für collect folgendermaßen aus (Das ist wirklich keine schöne Lösung):
```
List<Integer> list = numbers.stream().collect(() -> {
    List<Integer> l = new ArrayList<Integer>();
    l.add(0);
    return l;
}, (l, v) -> {
    int x = l.get(0).intValue() + v.intValue();
    l.set(0, x);
}, (l, m) -> {
    int x = l.get(0) + m.get(0);
    l.set(0, x);
});
assertThat(list.get(0).intValue()).isEqualTo(55);        
```
Und das nur mal am Rande. Es geht auch so:
```
assertThat(numbers.stream().mapToInt(i -> i.intValue()).sum()).isEqualTo(55);
assertThat(numbers.stream().mapToInt(Integer::intValue).sum()).isEqualTo(55);
assertThat(numbers.stream().mapToInt(i -> i).sum()).isEqualTo(55);
```

### TODO Hilft das?
`#reduce()` führt eine funktionale Reduktion aus. `#collect()` ändert einen existierenden Wert.

Von der `accumulator` Funktion werden die Eigenschaften associative, non-interfering,
stateless gefordert. Diese Eigenschaften sorgen dafür, dass der Akkumulator parallel
ausgeführt werden kann.

### // TODO // DAS IST ZU ÜBERARBEITEN --START--
Das hat seinen guten Grund und könnte man
als Tribut erachten an die Unzunlänglichkeiten von Java gegenüber einer 'echten' funktionalen Sprachen.
Die Methode `#reduce()` offenbart dann Schwächen, wenn inbesondere die Erstellung der
Ergebnisse bzw. Zwischenergebnisse von `accumulator` oder `combiner` aufwendige
Operationen sind. Ein typisches Beispiel wäre ein Stream aus Strings, die per `reduce`
konkateniert werden sollen. Der Akkumulator verbindet zwei Strings und erstellt ein neues String Objekt.
### // TODO // DAS IST ZU ÜBERARBEITEN --START--

Das String Objekt erfüllt dabei die Bedingung der Unveränderlichkeit. Beispiel:
```java
import static org.assertj.core.api.Assertions.assertThat;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import org.junit.Test;

...

List<String> strings = Arrays.asList("abc", "def", "ghi", "jkl", "mno", "pqr", "stu", "vwx", "yz");
assertThat(strings.stream().reduce("", (a, b) -> a + b)).isEqualTo("abcdefghijklmnopqrstuvwxyz");
```
Wie bereits aus der vor-Java-8-Welt bekannt, ist das Addieren von Strings die denkbar schlechteste
Variante mehrere Strings zu konkatenieren. Bei jeder Akkumulation wird ein neues String Objekt angelegt.
Als Alternative steht der StringBuilder zur Verfügung. Allerdings auch keine Lösung, da das
Akkumulationsergebnis selbst verändert wird und veränderlich ist. Das widerspricht der Anforderung
nach Zustandslosigkeit, was dann schwer wiegt, wenn statt eines einfachen Streams ein
paralleler Stream verwendet wird. In diesem Fall können Laufzeitfehler auftreten
da der `StringBuilder` nicht thread sicher ist. Bleibt also der `StringBuffer`, der
```java
import static org.assertj.core.api.Assertions.assertThat;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
import org.junit.Test;

...

List<String> strings = Arrays.asList("abc", "def", "ghi", "jkl", "mno", "pqr", "stu", "vwx", "yz");

assertThat(strings.stream().reduce(
    new StringBuilder(), StringBuilder::append, StringBuilder::append).toString())
        .isEqualTo("abcdefghijklmnopqrstuvwxyz");

// Problematisch ist dann ein paralleler Stream (wenn nicht ein Laufzeitfehler die Ausführung abbricht):
assertThat(strings.parallelStream().reduce(
    new StringBuilder(), StringBuilder::append, StringBuilder::append).toString())
        .isNotEqualTo("abcdefghijklmnopqrstuvwxyz");
```
Wie kann jetzt <code>Stream#collect(...)</code> hier helfen? Dazu schaut man sich am besten
die beiden Methodensignaturen an.
```java
interface Stream<T> {
    Optional<T> reduce(BinaryOperator<T> accumulator);
    T reduce(T identity, BinaryOperator<T> accumulator);
    <U> U reduce(U identity,
                 BiFunction<U, ? super T, U> accumulator,
                 BinaryOperator<U> combiner);

    <U> U collect(Supplier<U> supplier,
                  BiConsumer<U, ? super T> accumulator,
                  BiConsumer<U, U> combiner);
    <R, A> R collect(Collector<? super T, A, R> collector);
}
```

Was verbindet beide Methoden? Beide bearbeiten einen `Stream`. Beide Methoden benötigen
eine `accumulator` Funktion zur Bearbeitung und Verknüpfung der Stream Elemente.

Zur Erinnerung:
>Der `accumulator` bearbeitet ein Element aus dem Stream. Der `combiner` wird dann benötigt,
>wenn der `Stream` von mehreren Threads, also parallel, abgearbeitet wird. Der Stream wird
>dazu z.B. in n-Stücke aufgeteilt. Für jedes Stück wird eine Akkumulation gebildet.
>Die n-Akkumulationen werden per Combiner zusammen geführt.

Während `#reduce(...)` als Parameter für den `accumulator`
eine `BiFunction` erwartet, gibt sich `#collect(...)` mit
`BiConsumer` zufrieden. In der Dokumentation zu dem BiConsumer findet sich
folgender Hinweis:
 > Unlike most other functional interfaces, `BiConsumer` is expected to operate via side-effects.
Nur am Rande: Die gleiche Vereinbarung gilt auch für den verwandten `java.util.function.Consumer`.
Von einer `java.util.function.BiFunction` wird erwartet, dass sie seiteneffektfrei implementiert ist
(Dazu gibt es einen Artikel auf <a href="https://de.wikipedia.org/wiki/Wirkung_(Informatik)">Wikipedia</a>).

Was bedeutet das nun? Kann ich nicht seiteneffektfreie Funktionen schreiben und diese mit
`#collect(...)` parallel ausführen lassen? Die Antwort lautet ja und nein.

# TODO ??? Was unterscheidet reduce und collect ???
Der Unterschied ist sehr subtil. Reduce bietet vielleicht von der Definition her, die größte Sicherheit bei der
Verarbeitung eines parallelen Streams. Allerdings kann die Performance bei reduce leiden, da in jedem
Akkumulationsschritt ein neues Objekt erzeugt wird, welches unveränderlich ist/sein sollte. Deswegen
wird für den `accumulator` ein Parameter vom Typ `BiFunction` erwartet, welches ein
Ergebnis zurückliefert. `#collect(...)` erwartet einen `BiConsumer`, der kein
Ergebnis zurückliefert.

Es folgt nun ein Beispiel, in dem gezeigt wird, dass `#reduce(...)`
eine schlechtere Performance haben kann als das Pendant `#collect(...)`.
Die `#collect()` Variante ist hier signifikant schneller als die `#reduce()`
Variante.

```java
package misc;

import java.util.ArrayList;
import java.util.List;
import java.util.Random;
import java.util.function.Function;
import java.util.stream.Stream;

import org.joda.time.DateTime;
import org.junit.Test;

public class ReduceVersusCollectExamples {

    @Test
    public void joiningSomeStrings() {
        List<String> integers = integers(100_000);
        long runtimeWithReduce = runtime(
                integers.stream(), ReduceVersusCollectExamples::joinWithReduce);
        long runtimeWithCollect = runtime(
                integers.stream(), ReduceVersusCollectExamples::joinWithCollect);

        System.out.println("Reduce Millis: " + runtimeWithReduce);
        System.out.println("Collect Millis: " + runtimeWithCollect);
    }

    public static String joinWithReduce(Stream<String> stream) {
        return stream.reduce(
                "",
                String::concat,
                String::concat);
    }

    public static String joinWithCollect(Stream<String> stream) {
        return stream.collect(
                () -> new StringBuilder(),
                StringBuilder::append,
                StringBuilder::append).toString();
    }

    private long runtime(
            Stream<String> stream,
            Function<Stream<String>, String> streamFunction) {

        DateTime start = DateTime.now();
        String joinReduce = streamFunction.apply(stream);
        System.out.println("Length: " + joinReduce.length());
        DateTime end = DateTime.now();

        return end.getMillis() - start.getMillis();
    }

    private List<String> integers(int nums) {
        Random random = new Random();
        List<String> integers = new ArrayList<>();
        for (int i = 0; i < nums; i++) {
            integers.add(Integer.toString(random.nextInt()));
        }
        return integers;
    }

}
```

-----
# Weitere Links:
* [Der Blog Artikel zu <code>Stream#reduce()](https://kombjuda.blogspot.de/2017/06/java-8-collection-beispiele-streamreduce.html)
* [Angelika Langer | Java 8 Streams und Collectors](http://www.angelikalanger.com/Articles/EffectiveJava/76.Java8.Stream-Collectors/76.Java8.Stream-Collectors.html)
* [Seiteneffektreie Programmierung auf Wikipedia](https://de.wikipedia.org/wiki/Wirkung_(Informatik))
* [Reduce vs Collect](https://www.nosid.org/java8-stream-reduce-vs-collect.html)
* [Stackoverflow Diskussion über Collect-VS-Reduce](https://stackoverflow.com/questions/22577197/java-8-streams-collect-vs-reduce)

# Allgemeine Informationen zu Lambdas, Functions, Streams, etc.:
* [Java 8 Stream Tutorial](http://winterbe.com/posts/2014/07/31/java8-stream-tutorial-examples/)
