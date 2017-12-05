Zu dem Thema haben sich einige Größten bereits Gedanken gemacht:

* https://martinfowler.com/bliki/FlagArgument.html
* https://8thlight.com/blog/dariusz-pasciak/2015/05/28/alternatives-to-boolean-parameters.html

Es geht um die Frage, was ist besser? Ein Extraparameter?
```java
public void createProposal(Person person, Priority priority, boolean premiumCustomer) {
}
```
Oder auf den Extraparameter verzichten und dem API Benutzer eine weitere Methode zur Verfügung stellen?
```java
public class ProposalService {
    public void createProposal(Person person, Priority priority) {
        Proposal proposal = new Proposal(person, priority);
        premiumQueue.add(proposal);
    }

    public void createPremiumCustomerProposal(Person person, Priority priority) {
        Proposal proposal = new Proposal(person, priority);
        normalQueue.add(proposal);
}
```
Rein aus Gründen der Lesbarkeit ist die sprechende Variante mit der Extramethode, der Variante mit dem Extraparameter vorzuziehen.
```java
ProposalService proposalService = new ProposalService();
Person person = personService.findPerson(4711);

if (customerService.isPremiumCostumer()) {
    proposalService.createProposal(person, Priority.NORMAL);
} else {
    proposalService.createPremiumCustomerProposal(person, Priority.NORMAL);
}

// Oder als Variante mit dem Extraparameter:
proposalService.createProposal(person, Priority.NORMAL, customerService.isPremiumCustomer());
```



