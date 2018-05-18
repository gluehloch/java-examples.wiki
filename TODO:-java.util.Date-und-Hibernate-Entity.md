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

TODO: Falls die Entity aus der Datenbank gelesen wird, ist die Eigenschaft ``geburtstag`` vom Typ ``java.sql.Timestamp``. Das wird dann zu einem Problem, wenn ``geburtstag`` mit einem anderen ``java.util.Date`` verglichen wird. Ein Vergleich mit ``#equals()`` würde in diesem Fall nicht funktionieren.


