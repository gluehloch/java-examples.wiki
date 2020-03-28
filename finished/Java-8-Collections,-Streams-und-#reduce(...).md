<p>
Thema: Die unterschiedlichen <code>#reduce(...)</code> Methoden der Klasse <code>java.util.Stream</code>.
Betrachtet werden die Methoden:

<ol>
<li>
<a href="https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html#reduce-java.util.function.BinaryOperator-">
<pre>
Optional&lt;T&gt; java.util.Stream#reduce(BinaryOperator&lt;T&gt; accumulator)
</pre></a>
</li>

<li>
<a href="https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html#reduce-T-java.util.function.BinaryOperator-">
<pre>
T java.util.Stream#reduce(T identity,
                          BinaryOperator&lt;T&gt; accumulator)
</pre></a>
</li>

<li>
<a href="https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html#reduce-U-java.util.function.BiFunction-java.util.function.BinaryOperator-">
<pre>
&lt;U&gt; U java.util.Stream#reduce(U identity,
                              BiFunction&lt;U,? super T, U&gt; accumulator,
                              BinaryOperator&lt;U&gt; combiner)</pre></a>
</li>

</ol>
</p>

<p>
Gemein ist allen drei Varianten der Parameter <code>accumulator</code>. In den ersten beiden Varianten ist der <code>accumulator</code> vom
Typ <code>BinaryOperator&lt;T&gt;</code>. Der <code>BinaryOperator&lt;T&gt;</code> nimmt zwei Werte entgegen und liefert ein Ergebnis
zurück. Die beiden Eingabeparameter und der Rückgabewert sind vom gleichen Typ und entsprechen dem Typ des Streams.
Damit sind diese beiden Varianten zu verwenden, wenn es um z.B. um die Addition von Integer Werten aus einem Stream geht.
Also immer dann, wenn das Akkumulationsergebnis vom gleichen Typ ist wie der Stream.
</p>
<p>
Sollen die Längen der Strings aus einem Stream addiert werden, kommt die dritte Ausprägung ins Spiel:
Hier entspricht der <code>accumulator</code> einer <code>BiFunction&lt;U,? super T, U&gt;</code>.
Der zweite Parameter ist ein Element aus dem Stream. Der erste Parameter das Ergebnis aus der letzten
Akkumulation. Entsprechend dem Beispiel wäre also der erste Parameter ein Integer und der zweite
Parameter ein String. Das Ergebnis ist dann vom Typ Integer. Für das erste Element aus dem Stream
wird bei Anwendung der Akkumulation als erster Parameter (Erinnerung: Die Summe aller String-Längen)
<code>identity</code> verwendet. Für das Beispiel wäre dies sinnvollerweise die <code>0</code>.
Der dritte Parameter <code>combiner</code> wird bei einer parallelen Verarbeitung des Streams benötigt.
In den ersten beiden Varianten kann der Akkumulator als Combiner verwendet werden, da Eingabe- und
Ausgabetyp die gleichen sind. Um bei dem Beispiel zu bleiben: Zwei Threads teilen sich die Bearbeitung
des Streams. Es werden zwei Integer Werte ermittelt, die jeweils die Länge der Strings aus dem
jeweiligen Teil-Stream repräsentieren. Diese beiden Integer Werte werden vom Combiner addiert.
</p>

<p>
  Mathematisch ausgedrückt ist es vielleicht am anschaulichsten.
  Der zentrale Parameter <code>accumulator</code> repräsentiert eine Funktion
  (In der Java Welt ist es entweder ein <code>java.util.function.BinaryOperator</code> oder ein
  <code>java.util.function.BiFunction</code>) zur Berechnung der Reduktion.
  Allen drei Methoden ist dieser Parameter gemein.
  Es sei <code>f()</code> eine Funktion. <code>f()</code> wird auf alle
  Elemente des Stream rekursiv angewendet.
</p>

<pre>
f(f(f(a<sub>0</sub>, a<sub>1</sub>), a<sub>2</sub>), a<sub>3</sub>)
</pre>
Ein andere Darstellung ergibt sich, wenn statt einer Funktion ein (Bi-)Operator <code><i>op</i></code> verwendet wird.
<pre>
a<sub>0</sub> <i>op</i> a<sub>1</sub> <i>op</i> a<sub>2</sub> ...
</pre>
bzw. ganz allgemein
<pre>
a<sub>i</sub> <i>op</i> a<sub>i + 1</sub>
</pre>

<p>
Die binäre Funktion/der binäre Operator sollte folgenden funktionalen Anforderungen genügen:
<ul>
  <li>assoziativ: <code>a <i>op</i> (b <i>op</i> c) = (a <i>op</i> b) <i>op</i> c</code>.
    Darunter fallen solche Operationen wie die Addition, Multiplikation, Min, Max. Die Subtraktion ist
    z.B. nicht assoziativ: <code>(20-5)-4 &ne; 20-(5-4)</code>. Das gleiche gilt für die Division.
    Eine Stolperfalle für (hastige) Codeänderungen?
  </li>
  <li>Nicht störend (non-interfering).
    Wie kann man das verstehen? 
    Auf <a href="http://www.nosid.org/java8-stream-reduce-vs-collect.html">"NOSID-Java 8 stream reduce vs collect"</a> findet sich 
    eine gute Erklärung:
    <cite>
      Die reduce-Methode eignet sich ausschließlich für Reduktionen mit reinen Funktionen. Damit sind Funktionen gemeint,
      die beim Aufruf weder ihren eigenen Zustand, den Zustand der Übergabeparameter noch irgendwelchen global
      sichtbaren Zustand ändern. Sie geben lediglich eine Referenz auf ein Objekt zurück, das üblicherweise entweder
      neu erzeugt wird oder zumindest unveränderlich ist – in jedem Fall aber keine Auswirkungen auf den sonstigen
      Programmzustand hat.
    </cite>    
  </li>
  <li>
    zustandslos. Der <code>accumulator</code> darf keinen inneren, äußeren oder globalen Zustand besitzen.
    Passt irgendwie gut zu dem letzten Punkt.
  </li>
</ul>
Folgt man diesen Anforderungen erhält man eine im mathematischen Sinne echte Funktion.
</p>

<hr/>
<h3>Fall 1</h3>
<pre><b>Optional&lt;T&gt; java.util.Stream#reduce(BinaryOperator&lt;T&gt; accumulator)</b></pre>
<p>
Für die <code>#reduce(...)</code> aus <b>1</b> ergeben sich folgende Regeln für die Ergebnisberechnung:<br/>
<ul>
  <li>Leere Streams erzeugen ein leeres Ergebnis. Deswegen wird ein <code>Optional</code> als Rückgabeparameter verwendet.</li>
  <li>Ein 1-elementiger Stream liefert das erste und einzige Element zurück. Die Akkumulator Funktion wird auf das Element nicht angewendet!</li>
  <li>Auf mehrelementige Streams wird die <code>BinaryOperator</code> Funktion, wie beschrieben, angewendet.</li>
</ul>
</p>
<hr/>

<h3>Fall 2</h3>
<pre><b>T java.util.Stream#reduce(T identity, BinaryOperator&lt;T&gt; accumulator)</b></pre>
<p>
Das <code>#reduce(...)</code> aus <b>2</b> bekommt einen weiteren Parameter <code>identity</code>.
Mathematisch erfüllt es den folgenden Zweck: <code>a <i>op</i> id = a</code>.
Für die Addition wäre das z.B. die <code>0</code> oder für die Multiplikation die <code>1</code>.
<ul>
  <li>Leere Streams liefern die <code>identity</code> zurück. Im Gegensatz zu 1 kann das <code>Optional</code> als Rückgabeparameter entfallen.</li>
  <li>Für einen einelementigen Stream wird der Akkumulator mit den Parametern <code>identity</code> und dem Stream-Element aufgerufen.</li>
  <li>Auf mehrelementige Streams wird die <code>BinaryOperator</code> Funktion, wie beschrieben, angewendet. Die erste Akkumulation
    wird mit Hilfe der <code>identity</code> berechnet.
  </li>
</ul>
</p>
<hr/>

<h3>Fall 3</h3>
<pre>
<b>&lt;U&gt; U java.util.Stream#reduce(U identity,
                              BiFunction&lt;U,? super T, U&gt; accumulator,
                              BinaryOperator&lt;U&gt; combiner)
</b>
</pre>
<p>
  Dieser Fall wird benötigt, wenn der <code>accumulator</code> in der einfachen Form <code>BinaryOperator&lt;T&gt;</code>
  nicht verwendet werden kann. Siehe dazu oben in der Einleitung (Berechnung der Gesamtlänge aller Strings eines Streams).
<ul>
  <li>Leere Streams liefern die <code>identity</code> zurück.
    Im Gegensatz zu 1 kann das <code>Optional</code> als Rückgabeparameter entfallen.
  </li>
  <li>Für einen einelementigen Stream wird der Akkumulator mit den Parametern <code>identity</code>
    und dem Stream-Element aufgerufen. Der Rückgabetyp der Akkumulation ist ungleich dem Stream-Typ.
  </li>
  <li>Mehrelementige Streams werden wie aus Fall 2 bekannt verarbeitet. Falls der Stream für die
    Parallelverarbeitung aufgeteilt wird, kommt der <code>combiner</code> ins Spiel. Dieser sorgt
    dafür, das die Teilergebnisse zu einem Gesamtergebnis kombiniert werden.
    Für die Fälle 1 und 2 kann der Akkumulator für die Zusammenführung der Teilergebnisse selbst
    verwendet werden. Die Parametertypen für ein Ein- und Ausgabe sind hier gleich.
    Laut Javadoc wird die folgende Anforderung an einen <code>combiner</code> gestellt:
    <pre>combiner.apply(u, accumulator.apply(identity, t)) == accumulator.apply(u, t)</pre>
    Was heißt das? Egal, ob der Combiner bei der Verarbeitung des Streams verwendet wird oder nicht,
    das Endergebnis der Stream-Reduktion/Akkumulation muss gleich sein.
  </li>
</ul>
</p>
<hr/>

Nach der ganzen Theorie jetzt ein wenig Code zum ausprobieren (In der Theorie sind Theorie und Praxis gleich):
<pre>
import org.assertj.core.api.Assertions.*;
import org.junit.*;

List<String> strings = Arrays.asList("Abc", "Def", "Ghi", "Jkl", "Mno");

assertThat(strings.stream().reduce(0,
        (Integer sum, String string) -> sum + string.length(),
        (Integer sum1, Integer sum2) -> sum1 + sum2).intValue()).isEqualTo(15);
</pre>

<p>
Nach der ganzen Theorie nun einige Beispiele. In diesem Fall werden die Elemente einer Liste addiert.

Ich empfehle, den Code per Copy und Paste in die bevorzugte IDE zu übernehmen und den Test einmal auszuführen.
Das <code>assertThat()</code> stammt aus dem Package <code>org.assertj.core.api.Assertions.*</code>. Der Rest ist wohlbekannt.
</p>

<pre>
assertThat(
    Arrays.asList(<b>10, 20, 30</b>)
          .stream()
          .reduce(<b>(result, element) -> result + element</b>)
          .get())
          .isEqualTo(<b>60</b>);

assertThat(
    Arrays.asList(<b>10</b>)
          .stream()
          .reduce(<b>(result, element) -> result + element</b>)
          .get())
          .isEqualTo(<b>10</b>);

// Bei der Addition zweier Elemente soll das Ergebnis um 1 erhöht
// werden.
assertThat(
    Arrays.asList(<b>10, 20, 30</b>)
          .stream()
          .reduce(<b>(result, element) -> result + element + 1</b>)
          .get())
          .isEqualTo(<b>62</b>);
// Auf das erste Element wird die übergebene Funktion nicht angewendet!

assertThat(
    Arrays.asList(<b>10</b>)
          .stream()
          .reduce(<b>(result, element) -> result + element + 1</b>)
          .get())
         .isEqualTo(<b>10</b>);
// Auf das erste Element wird die übergebene Funktion nicht angewendet!

// Nun zusätzlich mit dem Parameter identity
assertThat(
    Arrays.asList(<b>10, 20, 30</b>)
          .stream()
          .reduce(<b>0, (result, element) -> result + element + 1)</b>)
          .isEqualTo(<b>63</b>);
// Die Funktion wird auf das erste Element angewendet. In diesem Fall
// wird der result Parameter mit dem identity Parameter vorbelegt.

assertThat(
    Arrays.asList(<b>10</b>)
         .stream()
         .reduce(<b>0, (result, element) -> result + element + 1)</b>)
         .isEqualTo(<b>11</b>);

assertThat(
    Arrays.asList(<b>666</b>)
         .stream()
         .reduce(<b>5</b>, (result, element) -> result + element))
         .isEqualTo(<b>671</b>);
// 666 + 5 => 671


// Ein Beispiel mit Combiner:
assertThat(Arrays.asList("Abc", "Def", "Ghi", "Jkl", "Mno")
         .stream()
         .reduce(0, (Integer sum, String string) -> sum + string.length(),
                    (Integer sum1, Integer sum2) -> sum1 + sum2)
         .intValue())
         .isEqualTo(15);

// Tückisch ...
List<String> strings = Arrays.asList("abc", "def", "ghi", "jkl", "mno", "pqr", "stu", "vwx", "yz");

// ... Sequentiell ausgefuehrt wäre das noch in Ordnung ...
assertThat(
    strings.stream().reduce(
        new StringBuilder(),
        StringBuilder::append,
        StringBuilder::append).toString()).isEqualTo("abcdefghijklmnopqrstuvwxyz");

// ... die parallele Streamverarbeitung verursacht aber einen Fehler ...
assertThat(
    strings.parallelStream().reduce(
        new StringBuilder(),
        StringBuilder::append,
        StringBuilder::append).toString()).<b>isNotEqualTo</b>("abcdefghijklmnopqrstuvwxyz");
</pre>

Gerade letztes Beispiel zeigt, dass die naive Verwendung von <code>reduce</code> interessante Fehler verursachen kann.
Problematisch in diesem Fall ist die Verwendung von <code>StringBuilder::append</code>, welches ein Element aus
dem Stream selbst verändert. Das fällt in die Kategorie <i>interfering</i> (störend beeinflussend, einmischend).

Die Codebeispiele finden sich auch auf GitHub unter <a href="https://github.com/gluehloch/java8-examples">Java 8 Examples</a>

<br/>
<hr/>
<h3>Weitere Hinweise und Beispiele:</h3>
<ul>
  <li><a href="https://docs.oracle.com/javase/tutorial/collections/streams/reduction.html">Oracle Java Collections and reduction.</a></li>
  <li><a href="http://www.angelikalanger.com/Articles/EffectiveJava/76.Java8.Stream-Collectors/76.Java8.Stream-Collectors.html">Angelika Langer Java 8 Stream und Collectors.</a></li>
  <li><a href="http://www.nosid.org/java8-stream-reduce-vs-collect.html">NOSID-Java 8 stream reduce vs collect</a></li>
  <li><a href="https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html#reduce-java.util.function.BinaryOperator-">Javadoc Stream#reduce(...)</a>
</ul>

<br/>
<hr/>
<h3>UPDATE:</h3>
<ul>
  <li><b>2017-08-15</b> Einleitung überarbeitet. Aktuelle Version des <a href="https://kombjuda.blogspot.de/2017/06/java-8-collection-beispiele-streamreduce.html">Blog Artikels</a> findet sich hier.</li>
</ul>
