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
public void createProposal(Person person, Priority priority) {
}
public void createPremiumProposal(Person person, Priority priority) {
}
```
Rein aus Gründen der Lesbarkeit ist die sprechende Variante mit der Extramethode, der Variante mit dem Extraparameter vorzuziehen.
