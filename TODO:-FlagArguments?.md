Heute die Frage: Wie soll man mit Flag-Parametern umgehen? Flag-Parameter sind boolesche Methodenparameter, die die Ausführung einer Methode steuern. Dazu am besten gleich anschaulich ein Beispiel:
```java
public class ProposalServiceWithExtraParam {
    public void createProposal(Person person, Priority priority, boolean premiumCustomer) {
        Proposal proposal = new Proposal(person, priority);
        if (premiumCustomer) {
            premiumQueue.add(proposal);
        } else {
            normalQueue.add(proposal);
        }
    }
}
```
Oder vielleicht auf den Extraparameter verzichten und dem API Benutzer eine weitere Methode zur Verfügung stellen?
```java
public class ProposalServiceWithExtraMethod {
    public void createProposal(Person person, Priority priority) {
        Proposal proposal = new Proposal(person, priority);
        premiumQueue.add(proposal);
    }

    public void createPremiumCustomerProposal(Person person, Priority priority) {
        Proposal proposal = new Proposal(person, priority);
        normalQueue.add(proposal);
}
```
Es geht um die Frage, was ist besser? Extraparameter? Rein aus Gründen der Lesbarkeit ist die sprechende Variante mit der Extramethode, der Variante mit dem Extraparameter vorzuziehen. Der Code, der diese API benutzen würde, könnte dann vermutlich folgendermaßen aussehen.
Hier mit dem Extraparameter:
```java
ProposalServiceWithExtraParam proposalService = new ProposalServiceWithExtraParam();
Person person = personService.findPerson(4711);
proposalService.createProposal(person, Priority.NORMAL, customerService.isPremiumCostumer(person));
```
Und jetzt mit der Extramethode:
```java
ProposalServiceWithExtraMethod proposalService = new ProposalServiceWithExtraMethod();
Person person = personService.findPerson(4711);

if (customerService.isPremiumCostumer(person)) {
    proposalService.createPremiumCustomerProposal(person, Priority.NORMAL);
} else {
    proposalService.createProposal(person, Priority.NORMAL);
}
```
Bleiben wir bei dem Beispiel oben, könnte man vielleicht die kompaktere Variante mit dem Extraparameter vorziehen. Uneindeutiger wird die Sache in dem folgenden Beispiel:
```java
ProposalServiceWithExtraParam proposalService = new ProposalServiceWithExtraParam();
Person person = personService.findPerson(4711);
proposalService.createProposal(person, Priority.NORMAL, customerService.bougthItems(person) > 10);
```
In diesem Fall wird der Premium-Status durch die Anzahl der gekauften Produkte ermittelt. Ist dieser größer als 10, wird ein Premium-Proposal erstellt. Jetzt ist es nicht mehr ganz so offensichtlich, was mit dem dritten Parameter gemeint ist. Umformuliert mit einem `if-then-else` erhält man folgenden Code:
```java
ProposalServiceWithExtraMethod proposalService = new ProposalServiceWithExtraMethod();
Person person = personService.findPerson(4711);

if (customerService.bougthItems(person) > 10) {
    proposalService.createPremiumCustomerProposal(person, Priority.NORMAL);
} else {
    proposalService.createProposal(person, Priority.NORMAL);
}
```
Möglicherweise ist hier die Schreibweise mit der Extramethode für den Leser besser zu verstehen.

Interessanterweise ist dieses Problem in anderen Sprachen nicht so dringend. In Javascript z.B. könnte man ein Parameterobjekt übergeben:
```Javascript
proposalService.createProposal({
    person: person,
    priority: Priority.NORMAL,
    premiumCustomer: customerService.bougthItems(person) > 10
});
```
In Groovy können die Parameter ebenfalls benannt werden:
```Groovy
proposalService.createProposal(
    person: person,
    priority: Priority.NORMAL,
    premiumCustomer: customerService.bougthItems(person) > 10
)
```
Ein klarer Vorteil für alle Sprachen, die benannte Methodenparameter erlauben.

Zu dem Thema haben sich einige Größen bereits Gedanken gemacht:

* https://martinfowler.com/bliki/FlagArgument.html
* https://8thlight.com/blog/dariusz-pasciak/2015/05/28/alternatives-to-boolean-parameters.html



