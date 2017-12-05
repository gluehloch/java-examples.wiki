Heute die Frage: Wie soll man mit Flag-Parametern umgehen? Flag-Parameter sind Methodenparameter, die die Ausführung einer Methode beeinflussen. Am besten gleich anschaulich mit einem Beispiel:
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

Zu dem Thema haben sich einige Größen bereits Gedanken gemacht:

* https://martinfowler.com/bliki/FlagArgument.html
* https://8thlight.com/blog/dariusz-pasciak/2015/05/28/alternatives-to-boolean-parameters.html

Es geht um die Frage, was ist besser? Extraparameter? Rein aus Gründen der Lesbarkeit ist die sprechende Variante mit der Extramethode, der Variante mit dem Extraparameter vorzuziehen. Der Code, der diese API benutzen würde, könnte dann vermutlich folgendermaßen aussehen.
Hier mit dem Extraparameter:
```java
ProposalServiceWithExtraParam proposalService = new ProposalServiceWithExtraParam();
Person person = personService.findPerson(4711);
proposalService.createProposal(person, Priority.NORMAL, customerService.isPremiumCostumer());
```
Und jetzt mit der Extramethode:
```java
ProposalServiceWithExtraMethod proposalService = new ProposalServiceWithExtraMethod();
Person person = personService.findPerson(4711);

if (customerService.isPremiumCostumer()) {
    proposalService.createProposal(person, Priority.NORMAL);
} else {
    proposalService.createPremiumCustomerProposal(person, Priority.NORMAL);
}
```



