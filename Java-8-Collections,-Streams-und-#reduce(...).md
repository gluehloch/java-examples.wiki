Als erstes ein Beispiel für die Anwendung der Methode <code>java.util.Stream#reduce(result, element)</code>. Die Mechanik steckt in den beiden Parametern <code>result</code> und <code>element</code> der Lambda Funktion, die der Methode <code>#reduce(...)</code> übergeben wird. Die Methode <code>reduce</code> iteriert über alle Elemente der Collection. Für jedes Element -bis auf das erste Element- wird die übergebene Funktion ausgeführt. Dabei sind die Parameter folgendermaßen belegt: Das Ergebnis des letzten Funktionsaufrufs wandert als <code>result</code> Argument in den Funktionsaufruf. Der Parameter <code>element</code> stellt das gerade aktuelle Element der Iteration dar.
<br />
Frage: Was passiert mit dem ersten Element? Für das erste Element gibt es kein <code>result</code> Argument, welches übergeben werden kann?
<br />
Antwort: Für das erste Element wird die übergebene Funktion nicht aufgerufen. Das erste Element ist der <code>result</code> Parameter für den Funktionsaufruf für das zweite Element. Falls man die Methode <code>sumUpSingleElementCollection</code> debuggen möchte und einen Breakpoint auf die Zeile <code>return result + element</code> setzt, wird man feststellen, dass diese Zeile Code nicht durchlaufen wird.

<pre>
import java.util.Arrays;
import java.util.List;

import static org.assertj.core.api.Assertions.*;
import org.junit.Test;

public class JavaCollectionExamples {

    @Test
    public void sumUpAllCollectionElements() {
        List&lt;Integer&gt; integers =
            Arrays.asList(0, 1, 2, 3, 4, 5, 6, 7, 8, 9);

        int sum = integers.stream().reduce(
            (Integer result, Integer element) -> {
                return result + element;
        }).get();

        assertThat(sum).isEqualTo(45);
        System.out.printf("Summe: %1$d%n", sum);
    }

    @Test
    public void sumUpSingleElementCollection() {
        List&lt;Integer&gt; integers = Arrays.asList(100);

        int sum = integers.stream().reduce(
            (Integer result, Integer element) -> {
                // Für eine 1-elementige Collection wird diese
                // Funktion nicht aufgerufen.
                return result + element;
        }).get();

        assertThat(sum).isEqualTo(100);
        System.out.printf("Summe: %1$d%n", sum);
    }

    @Test
    public void sumUpAllCollectionElementsAsOneLiner() {
        List&lt;Integer&gt; integers =
            Arrays.asList(0, 1, 2, 3, 4, 5, 6, 7, 8, 9);

        // Die Parametertypen können entfallen. Diese ergeben
        // sich über die Schnittstellenbeschreibung der reduce
        // Methode. Ebenfalls nicht notwendig ist das Keyword 'return'.
        int sum = integers.stream()
                          .reduce((result, element) -> result + element).get();

        assertThat(sum).isEqualTo(45);
        System.out.printf("Summe: %1$d%n", sum);
    }

}
</pre>

Die Codebeispiele finden sich auch auf GitHub unter <a href="https://github.com/gluehloch/java8-examples">Java 8 Examples</a>
