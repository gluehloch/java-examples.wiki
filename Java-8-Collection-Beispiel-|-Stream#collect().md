<p>
  Als Ergänzung zum letzten Blogeintrag heute der Kollege von <code>Stream#reduce()</code>:
</p>
<pre>java.util.Stream#collect()</pre>

<p>
  Die beiden Methoden sind sich in ihrer Arbeitsweise ähnlich. Collect stellt dabei weniger
  strenge Anforderungen an die übergebenen Parametern. Das könnte man als Tribut an die
  Unzunlänglichkeit von Java gegenüber einer echten funktionalen Sprachen erachten.
  
  Collect ...
</p>

<pre>
interface Stream&lt;T&gt; {
    &lt;U&gt; U reduce(U identity,
                 BiFunction&lt;U, ? super T, U&gt; accumulator,
                 BinaryOperator&lt;U&gt; combiner);

    &lt;U&gt; U collect(Supplier&lt;U&gt; supplier,
                  BiConsumer&lt;U, ? super T&gt; accumulator,
                  BiConsumer&lt;U, U&gt; combiner);
}
</pre>
<p>
  Was verbindet beide Methoden? Beide bearbeiten einen <code>Stream</code>. Beide Methoden benötigen
  eine <code>accumulator</code> Funktion aus Parameter.

  Der <code>accumulator</code> bearbeitet
  ein Element aus dem Stream. Der <code>combiner</code> wird dann benötigt, wenn der <code>Stream</code> von
  mehreren Threads, also parallel, abgearbeitet wird. Der Stream wird dazu z.B. in n-Stücke aufgesteilt.
  Für jedes Stück wird eine Akkumulation gebildet. Die n-Akkumulationen werden per Combiner zusammen
  geführt.
</p>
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
<pre>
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
        List&lt;String&gt; integers = integers(100_000);
        long runtimeWithReduce = runtime(
                integers.stream(), ReduceVersusCollectExamples::joinWithReduce);
        long runtimeWithCollect = runtime(
                integers.stream(), ReduceVersusCollectExamples::joinWithCollect);

        System.out.println("Reduce Millis: " + runtimeWithReduce);
        System.out.println("Collect Millis: " + runtimeWithCollect);
    }

    public static String joinWithReduce(Stream&lt;String&gt; stream) {
        return stream.reduce(
                "",
                String::concat,
                String::concat);
    }

    public static String joinWithCollect(Stream&lt;String&gt; stream) {
        return stream.collect(
                () -&gt; new StringBuilder(),
                StringBuilder::append,
                StringBuilder::append).toString();
    }

    private long runtime(
            Stream&lt;String&gt; stream,
            Function&lt;Stream&lt;String&gt;, String&gt; streamFunction) {

        DateTime start = DateTime.now();
        String joinReduce = streamFunction.apply(stream);
        System.out.println("Length: " + joinReduce.length());
        DateTime end = DateTime.now();

        return end.getMillis() - start.getMillis();
    }

    private List&lt;String&gt; integers(int nums) {
        Random random = new Random();
        List&lt;String&gt; integers = new ArrayList&lt;&gt;();
        for (int i = 0; i &lt; nums; i++) {
            integers.add(Integer.toString(random.nextInt()));
        }
        return integers;
    }

}
</pre>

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
