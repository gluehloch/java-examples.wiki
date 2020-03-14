# Spring Security Pitfalls

Zunächst ein paar Konzepte, Stichwörter im Zusammenhang
mit Spring-Security. Hier geht es vor allem um Spring-Security
im Web Umfeld.

Eine beispielhafte Umsetzung findet sich hier
[GitHub/Spring-Boot-Demo](https://github.com/gluehloch/springboot-demo)

Zentrale Begriffe:

* Authentifizierung (authentication):
  Login (User/Password). Hier in dem Beispiel erhält der Client
  nach erfolgreichem Login ein sogenanntes JWT (Jason-Web-Token).
  Dieses Token verwendet der Client in weiteren Anfragen zur
  Identifizierung an den (Web-)Server.
* Autorisierung (authorization):
  Prüfung, ob Anwender die passende Berechtigung für
  den Zugriff auf eine Resource besitzt.
* Filter: Ein Konzept aus der Servlet API. Ein Filter entspricht
  vom Konzept her einem Proxy aus der objektorientierten Welt.
  Jede Server-Anfrage wird von einem Filter begutachtet. Dieser
  Filter kann z.B. Header-Parameter, Cookies oder andere HTTP-Request
  Informationen auslesen. Ggf. eine Anfrage beantworten oder umleiten.
  Hier sind jetzt zwei Filter interessant: Einen
  Authentication-Filter und einen Authorization-Filter.


# Links
* [Spring Security](https://spring.io/projects/spring-security)
* [Spring Boot Demo](https://github.com/gluehloch/springboot-demo)
* [JWT](https://jwt.io/)
* [JJWT Java Implementierung für JWT](https://github.com/jwtk/jjwt)
* [Auth0 Java Implementierung für JWT](https://github.com/auth0/java-jwt)
* [Servlet API - Filter](https://tomcat.apache.org/tomcat-5.5-doc/servletapi/javax/servlet/Filter.html)