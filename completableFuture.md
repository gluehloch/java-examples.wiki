# CompletableFuture

Das `CompletableFuture` wurde mit Java 8 eingeführt und ist ein Teil des
Packages `java.util.concurrent`. Die Beispiele:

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