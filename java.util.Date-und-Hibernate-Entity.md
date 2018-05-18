```Java
@Entity
@Table("PERSON")
public class Person {
    @Id
    @Column(name = "PERSON_ID")
    private Long personId;
    @Column(name = "NAME")
    private String name;
    @Column(name = "VORNAME")
    private String vorname;
    @Column(name = "GEBURTSTAG")
    private java.util.Date geburtstag;
    ...
}
```