Als Ergänzung zum letzten Blogeintrag heute der Kollege von <code>Stream#reduce()</code>:
```java
java.util.Stream#collect()
```

Die beiden Methoden sind sich in ihrer Arbeitsweise ähnlich. Collect stellt dabei weniger
strenge Anforderungen an die übergebenen Parameter. Das hat seinen guten Grund und könnte man
als Tribut erachten an die Unzunlänglichkeiten von Java gegenüber einer 'echten' funktionalen Sprachen.
Die Methode <code>#reduce()</code> offenbart dann Schwächen, wenn inbesondere die Erstellung der
Ergebnisse bzw. Zwischenergebnisse von <code>accumulator</code> oder <code>combiner</code> aufwendige
Operationen sind. Ein typisches Beispiel wäre ein Stream aus Strings, die per <code>reduce</code>
konkateniert werden sollen. Der Akkumulator verbindet zwei Strings und erstellt ein neues String Objekt.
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
Wie bereits aus der Vergangenheit bekannt, ist dies die schlechteste Variante einen String zu
konkatenieren. Bei jeder Akkumulation wird ein neues String Objekt angelegt. Als Alternative
steht der StringBuilder zur Verfügung. Allerdings auch keine perfekte Lösung, da das
Akkumulationsergebnis selbst verändert wird und veränderlich ist. Das widerspricht der Anforderung
nach Zustandslosigkeit, was dann schwer wiegt, wenn statt eines einfachen Streams ein
paralleler Stream verwendet wird.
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

// Problematisch ist dann ein paralleler Stream:
assertThat(strings.parallelStream().reduce(
    new StringBuilder(), StringBuilder::append, StringBuilder::append).toString())
        .isNotEqualTo("abcdefghijklmnopqrstuvwxyz");
```
Wie kann jetzt <code>Stream#collect(...)</code> hier helfen? Dazu schaut man sich am besten
die beiden Methodensignaturen an.
```java
interface Stream<T> {
    <U> U reduce(U identity,
                 BiFunction<U, ? super T, U> accumulator,
                 BinaryOperator<U> combiner);

    <U> U collect(Supplier<U>; supplier,
                  BiConsumer<U, ? super T> accumulator,
                  BiConsumer<U, U> combiner);
}
```

Was verbindet beide Methoden? Beide bearbeiten einen <code>Stream</code>. Beide Methoden benötigen
eine <code>accumulator</code> Funktion zur Bearbeitung und Verknüpfung der Stream Elemente.

Der <code>accumulator</code> bearbeitet
ein Element aus dem Stream. Der <code>combiner</code> wird dann benötigt, wenn der <code>Stream</code> von
mehreren Threads, also parallel, abgearbeitet wird. Der Stream wird dazu z.B. in n-Stücke aufgesteilt.
Für jedes Stück wird eine Akkumulation gebildet. Die n-Akkumulationen werden per Combiner zusammen
geführt.

<p>
  // TODO Ist das so???
  Die <code>identity</code> oder der <code>supplier</code>
  liefert ein Objekt zur (Zwischen-)Speicherung der Akkumulationsergebnisse.


</p>
<p>
  Während <code>#reduce(...)</code> als Parameter für den <code>accumulator</code> eine <code>BiFunction</code> erwartet,
  gibt sich <code>#collect(...)</code> mit <code>BiConsumer</code> zufrieden. In der Dokumentation zu dem BiConsumer findet
  sich folgender Hinweis:
  <blockquote>
    Unlike most other functional interfaces, <code>BiConsumer</code> is expected to operate via side-effects.
  </blockquote>
  Nur am Rande: Die gleiche Vereinbarung gilt auch für den verwandten <code>java.util.function.Consumer</code>.
  Von einer <code>java.util.function.BiFunction</code> wird erwartet, dass sie seiteneffektfrei implementiert ist
  (Dazu gibt es einen Artikel auf <a href="https://de.wikipedia.org/wiki/Wirkung_(Informatik)">Wikipedia</a>).
</p>
<p>
  Was bedeutet das nun? Kann ich nicht seiteneffektfreie Funktionen schreiben und diese mit <code>#collect(...)</code>
  parallel ausführen lassen? Die Antwort lautet ja und nein.
</p>
<p>
  ??? Was unterscheidet reduce und collect ???
</p>
<p>
  Der Unterschied ist sehr subtil. Reduce bietet vielleicht von der Definition her, die größte Sicherheit bei der
  Verarbeitung eines parallelen Streams. Allerdings kann die Performance bei reduce leiden, da in jedem
  Akkumulationsschritt ein neues Objekt erzeugt wird, welches unveränderlich ist/sein sollte. Deswegen
  wird für den <code>accumulator</code> ein Parameter vom Typ <code>BiFunction</code> erwartet, welches ein
  Ergebnis zurückliefert. <code>#collect(...)</code> erwartet einen <code>BiConsumer</code>, der kein
  Ergebnis zurückliefert.
</p>
<p>
  Es folgt nun ein Beispiel, in dem gezeigt wird, dass <code>#reduce(...)</code>
  eine schlechtere Performance haben kann als das Pendant <code>#collect(...)</code>.
  Die <code>#collect()</code> Variante ist hier signifikant schneller als die <code>#reduce()</code>
  Variante.
</p>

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
        List&lt;String&gt; integers = new ArrayList&lt;&gt;();
        for (int i = 0; i &lt; nums; i++) {
            integers.add(Integer.toString(random.nextInt()));
        }
        return integers;
    }

}
```

<hr/>
<h3>Weitere Links:</h3>
<ul>
  <li>
    <a href="https://kombjuda.blogspot.de/2017/06/java-8-collection-beispiele-streamreduce.html">Der Blog Artikel zu <code>Stream#reduce()</code></a>
  </li>
  <li>
    <a href"http://www.angelikalanger.com/Articles/EffectiveJava/76.Java8.Stream-Collectors/76.Java8.Stream-Collectors.html">Angelika Langer | Java 8 Streams und Collectors</a>
  </li>
  <li>
    Seiteneffektreie Programmierung auf Wikipedia: <a href="https://de.wikipedia.org/wiki/Wirkung_(Informatik)">Wikipedia</a>
  </li>
  <li>
    <a href="https://www.nosid.org/java8-stream-reduce-vs-collect.html">Reduce vs Collect</a>
  </li>
  <li>
    <a href="https://stackoverflow.com/questions/22577197/java-8-streams-collect-vs-reduce">Stackoverflow Diskussion über Collect-VS-Reduce</a>
  </li>
</ul>

<h3>Allgemeine Informationen zu Lambdas, Functions, Streams, etc.:</h3>
<ul>
  <li><a href="http://winterbe.com/posts/2014/07/31/java8-stream-tutorial-examples/">Java 8 Stream Tutorial</a></li>
</ul>
