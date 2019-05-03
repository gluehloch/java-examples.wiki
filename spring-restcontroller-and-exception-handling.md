# Spring WebMvc und das Exception Handling

Wer das erste mal einen klassischen Rest-Service mit Spring schreibt, also einen
`@RestController` implementiert, der JSON (application/json; charset=utf-8) als
Reponse ausliefert, kommt irgendwann auf die Idee, ebenfalls Fehlerzustände
als JSON Response mit einem passenden HttpStatus Code auszuliefern.

Per Default erhält der Client den HTTP-Statuscode 500, wenn innerhalb des
`@RestController` eine Exception geworfen wird. Das Ganze eingebettet in der
Standardfehlerseite des Webservers. Als Antwort auf einen Restservice
denkbar ungeeignet.

Eventuell möchte man einen Request auf die fachliche Korrektheit seiner
Parameter überprüfen. Falls die Prüfung negativ ausfällt, sollen spezielle
Http Status Codes (siehe [Wikipedia HTTP StatusCodes](https://de.wikipedia.org/wiki/HTTP-Statuscode))
ausgeliefert werden. Z.B. könnte sich der Statuscode 400 `BAD REQUEST` oder
422 `UNPROCESSABLE ENTITY` für das Beispiel anbieten.

Wie sieht eine Implementierung dazu aus?  Auf GitHub habe ich ein
[Beispielprojekt](https://github.com/gluehloch/registrationservice) angelegt.
Der Webservice nimmt Benutzer Registrierungen entgegen und vermerkt,
ob der Benutzer dem Speichern von Cookies zugestimmt hat. Der CookieController
ist z.B. ein einfacher `@RestController`.
