# CompletableFuture

Das `CompletableFuture` wurde mit Java 8 eingeführt und ist ein Teil des
Packages `java.util.concurrent`.

Die Beispiele:

## Erfolgreiche asynchrone Verarbeitung

Das erste Beispiel zeigt eine typische (sehr einfache) asynchrone Verarbeitung.
Die asynchrone Verarbeitung wird in der Methode `#calculateAsync()` (siehe [1])
gestartet. `CompletableFuture#get()` (siehe [2]) wartet auf die Fertigstellung
der Berechnung und liefert das berechnete Ergebnis.

In [3] wird ein CompletableFuture direkt mit dem berechneten Ergebnis erzeugt.
```
/**
 * Startet einen Thread und übergibt als Synchronisationspunkt ein
 * CompletableFuture. Der Thread meldet über CompletableFuture#complete(...)
 * die fertige Berechnung.
 */
private CompletableFuture<String> calculateAsync()
        throws InterruptedException {

    CompletableFuture<String> completableFuture = new CompletableFuture<>();

    Executors.newCachedThreadPool().submit(() -> {
        Thread.sleep(500);
        completableFuture.complete("Hello");
        return null;
    });

    return completableFuture;
}

private CompletableFuture<String> calculateAsync2() {
    return CompletableFuture.completedFuture("Hello2");
}

@Test
public void completableFuture() throws Exception {
    /* (1) */
    CompletableFuture<String> future = calculateAsync();

    /* (2) */
    String result = future.get();
    assertThat(result).isEqualTo("Hello");
    assertThat(future.isCompletedExceptionally()).isFalse();

    /* (3) */
    assertThat(calculateAsync2().get()).isEqualTo("Hello2");
}
```

## Abgebrochene asynchrone Verarbeitung

In dem nächsten Beispiel wird die Verarbeitung über `CompletableFuture#cancel(boolean)`
abgebrochen. Am Synchronisationspunkt `#get()` erhält der Aufrufer eine
`CancellationException`.

```
private CompletableFuture<String> calculateAsyncWithCancellation()
        throws InterruptedException {

    CompletableFuture<String> completableFuture = new CompletableFuture<>();

    Executors.newCachedThreadPool().submit(() -> {
        Thread.sleep(500);
        // Der Parameter in #cancel(boolean) hat keinen Einfluss.
        // Die Verarbeitung wird abgebrochen. Der Aufrufer erhaelt eine
        // CancellationException.
        completableFuture.cancel(false);
        return null;
    });

    return completableFuture;
}

@Test
public void cancelCompletableFuture()
        throws InterruptedException, ExecutionException {

    CompletableFuture<String> future = calculateAsyncWithCancellation();

    try {
        future.get(); // CancellationException
        fail("Expected CancellationException");
    } catch (CancellationException ex) {
        assertThat(future.isCancelled()).isTrue();
        assertThat(future.isCompletedExceptionally()).isTrue();
    }
}
```

## Utility Methoden

Neben den oben genannten Möglichkeiten bietet `CompletableFuture` einen
ganzen Blumenstrauß an weiteren hilfreichen Methoden.
Z.B. `#completeAsync(Supplier)` nimmt eine Funktion entgegen, die
asynchron mit Hilfe des `ForkJoinPool#commonPool()` verarbeitet wird.

```
@Test
public void completeAsyncOfCompletableFuture() throws Exception {
    CompletableFuture<String> cf = new CompletableFuture<>();
    cf.completeAsync(() -> { return "Hallo"; });
    assertThat(cf.get()).isEqualTo("Hallo");
}
```

Mit `#runAsync(Runnable)` kann eine parameterlose Funktion übergeben werden.
Ein Rückgabeparameter entfällt ebenfalls. In dem Beispiel verwende
ich eine Variable, die außerhalb der Funktion liegt. Im Sinne der
funktionalen Programmierung ist das nicht optimal. In diesem Fall
wöre `#completeAsync()` die bessere Wahl.

```
@Test
public void runAsyncOfCompletableFuture() throws Exception {
    final StringBuilder sb = new StringBuilder();
    CompletableFuture<Void> cf = CompletableFuture.runAsync(() -> {
        sb.append("Start calculation ...");
    });

    cf.get();
    assertThat(sb.toString()).isEqualTo("Start calculation ...");
}
```

## Mehrfach Synchronisierung

Um verschiedene nebenläufige Tasks zu einem gemeinsamen Synchronisationspunkt
zu bringen, hat `CompletableFuture` eine Lösung zur Verfügung. In dem
Beispiel werden drei CompletableFutures instanziert und per `#allOff()`
zu einem neuen CompletableFuture zusammen gefasst.

```
@Test
public void completableFutureWithMultipleParallelTasks() throws Exception {
    CompletableFuture<String> future1 = CompletableFuture
            .supplyAsync(() -> "Hello");
    CompletableFuture<String> future2 = CompletableFuture
            .supplyAsync(() -> "Beautiful");
    CompletableFuture<String> future3 = CompletableFuture
            .supplyAsync(() -> "World");

    CompletableFuture<Void> combinedFuture = CompletableFuture
            .allOf(future1, future2, future3);

    combinedFuture.get();

    assertThat(future1.isDone()).isTrue();
    assertThat(future2.isDone()).isTrue();
    assertThat(future3.isDone()).isTrue();
}
```
