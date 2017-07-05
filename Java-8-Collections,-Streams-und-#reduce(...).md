<p>
  <b>TL;DR</b>: <code>#reduce()</code> nicht anwenden! Zu kompliziert.
</p>

<p>
Thema heute: Die unterschiedlichen <code>#reduce(...)</code> Methoden der Klasse <code>java.util.Stream</code>.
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
                              BiFunction&lt;U,? super T, U&gt accumulator,
                              BinaryOperator&lt;U&gt combiner)</pre></a>
</li>

</ol>
</p>

Der zentrale Parameter <code>accumulator</code> repräsentiert eine Funktion <code>java.util.function.BinaryOperator</code> zur Berechnung der Reduktion.
Allen drei Methoden ist dieser Parameter gemein.
Was passiert hier? Mathematisch ausgedrückt ist es vielleicht am anschaulichsten. Es sei <code>f()</code> eine Funktion. <code>f()</code> wird auf alle
Elemente des Stream rekursiv angewendet.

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
  <li>assoziativ: <code>a <i>op</i> (b <i>op</i> c) = (a <i>op</i> b) <i>op</i> c</code>. Darunter fallen solche Operationen wie die Addition, Multiplikation, Min, Max. Die Subtraktion ist z.B. nicht assoziativ: <code>(20-5)-4 &ne; 20-(5-4)</code>. Das gleiche gilt für die Division. Eine Stolperfalle für schnelle Codeänderungen.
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

<h3>Fall 1</h3>
<pre><b>Optional&lt;T&gt; java.util.Stream#reduce(BinaryOperator&lt;T&gt; accumulator)</b></pre>
<p>
Für die <code>#reduce(...)</code> aus <b>1</b> ergeben sich folgende Regeln für die Ergebnisberechnung:<br/>
<ul>
  <li>Leere Streams erzeugen ein leeres Ergebnis. Deswegen wird ein <code>Optional</code> als Rückgabeparameter verwendet.</li>
  <li>Ein 1-elementiger Stream liefert das erste und einzige Element zurück.</li>
  <li>Auf mehrelementige Streams wird die <code>BinaryOperator</code> Funktion, wie beschrieben, angewendet.</li>
</ul>
</p>

<h3>Fall 2</h3>
<pre><b>T java.util.Stream#reduce(T identity, BinaryOperator&lt;T&gt; accumulator)</b></pre>
<p>
Das <code>#reduce(...)</code> aus <b>2</b> bekommt einen weiteren Parameter <code>identity</code>. Mathematisch erfüllt es den folgenden Zweck: <code>a <i>op</i> id = a</code>. Für die Addition wäre das die <code>0</code> oder für die Multiplikation die <code>1</code>.
<ul>
  <li>Leere Streams liefern die <code>identity</code> zurück. Im Gegensatz zu 1 kann das <code>Optional</code> als Rückgabeparameter entfallen.</li>
  <li>Ein 1-elementiger Stream liefert das erste und einzige Element zurück.</li>
  <li>Auf mehrelementige Streams wird die <code>BinaryOperator</code> Funktion, wie beschrieben, angewendet.</li>
</ul>
</p>

<h3>Fall 3</h3>
<pre><b>
&lt;U&gt; U java.util.Stream#reduce(U identity,
                              BiFunction&lt;U,? super T, U&gt accumulator,
                              BinaryOperator&lt;U&gt combiner)
</b></pre>
<p>
Dieser Fall wird benötigt, wenn der <code>accumulator</code> in der einfachen Form

<pre>BinaryOperator&lt;T&gt;</pre>

nicht verwendet werden kann. In der einfachen Form sind Eingangs- und Ausgangsparameter vom selben Typ. In dieser Variante wird ein
<code>accumulator</code> mit folgender Signatur erwartet:

<pre>BiFunction&lt;U,? super T, U&gt</pre>

Der Rückgabetyp <code>U</code> entspricht dem Typen des ersten Eingabeparameters. Der zweite Parametertyp <code>T</code> entspricht den Datentypen aus dem Stream.
Damit sind Akkumulatoren möglich, die z.B. die Längen der Strings eines Streams (Typ <code>String</code>) ermitteln und diese Längen (Typ <code>Integer</code>)
komulieren. Dazu gesellt sich ein weiterer Parameter: Der <code>combiner</code>.
</p>

<p>
Ein <code>accumulator</code>, der die Längen aller Strings aus einem Stream addiert, hat die Eingangsparameter <code>Integer</code> (die Länge aller bisher gelesenen Strings) und <code>String</code> (der aktuell zu verarbeitende String). Der Return-/Ausgangsparameter ist ein <code>Integer</code>.
In diesem Fall würde der <code>accumulator</code> der Signatur <code>BiFunction&lt;String, Integer, String&gt</code> entsprechen.

Bei der parallelen Akkumulation des Streams ergibt sich jetzt ein Problem. Im einfachsten Fall wird der Stream in zwei Streams aufgeteilt.
Nach Abarbeitung beider Teil-Streams ergeben sich zwei Ergebnisse (jeweils vom Typ <code>Integer</code>).
Diese beiden Teilergebnisse müssen nun zusammen geführt werden.
Über einen Akkumulator wie in Fall 1 oder Fall 2 ist das nicht möglich, da Ein- und Ausgabeparameter unterschiedliche Typen repräsentieren.
Damit ist geklärt, warum hier ein weiterer Parameter aufgeführt wird: Der <code>combiner</code>.
Dieser kombiniert die Ergebnisse der Akkumulatoren, wenn der Stream parallel verarbeitet wird.
Laut Javadoc wird folgendes für den <code>combiner</code> gefordert:
<pre>combiner.apply(u, accumulator.apply(identity, t)) == accumulator.apply(u, t)</pre>

Passend zu dem Beispiel ein wenig Code:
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

// Ein Beispiel mit Combiner:
assertThat(Arrays.asList("Abc", "Def", "Ghi", "Jkl", "Mno")
         .stream()
         .reduce(0, (Integer sum, String string) -> sum + string.length(),
                    (Integer sum1, Integer sum2) -> sum1 + sum2)
         .intValue())
         .isEqualTo(15);

// Tückisch ...
List<String> strings = Arrays.asList("abc", "def", "ghi", "jkl", "mno", "pqr", "stu", "vwx", "yz");

// ... Sequentiell ausgefuehrt ware das noch in Ordnung ...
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
dem Stream selbst verändert. Das fällt in die Kategorie <i>interfering</i>.

Die Codebeispiele finden sich auch auf GitHub unter <a href="https://github.com/gluehloch/java8-examples">Java 8 Examples</a>



<br/>
Weitere Hinweise und Beispiele:
<ul>
  <li><a href="https://docs.oracle.com/javase/tutorial/collections/streams/reduction.html">Oracle Java Collections and reduction.</a></li>
  <li><a href="http://www.angelikalanger.com/Articles/EffectiveJava/76.Java8.Stream-Collectors/76.Java8.Stream-Collectors.html">Angelika Langer Java 8 Stream und Collectors.</a></li>
  <li><a href="http://www.nosid.org/java8-stream-reduce-vs-collect.html">NOSID-Java 8 stream reduce vs collect</a></li>
  <li><a href="https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html#reduce-java.util.function.BinaryOperator-">Javadoc Stream#reduce(...)</a>
</ul>


