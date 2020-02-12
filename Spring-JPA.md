                                     
                                      
                                      0)Object Vs Relational Model
                                      i)Pre-JPA Vs JPA approach
                                     ii)Hibernate Vs JPA 
                                     iii)Components of JPA
                                     iv)Annotations

**Object Vs Relational Model:**

|Object Model|Relational Model|
|--|--|
|i)Single-class(fine-grained)/Multiple-classes(Coarse-grained) can be combined to denote a single object (**Granularity**)|Granularity is not achievable,it has only tables & columns|
|ii)If 2 Objects are having the same id value, they are considered same (**Identity**)<br>|No 2 rows can have the same primary key|
|iii)Object References are directional, we can specify the object reference in necessary classes|Foreign Key associations are not directional|
|Writing Too many Sql Queries |Not required|
|Sql Queries needs to be rewritten if database is changed|ORM/JPA will take care of it|
|Retrieving data needs to be iterated from ResultSet and mapped to a new object manually|It provides a readymade object without hassle|

**Pre-JPA Vs JPA :**(https://dzone.com/articles/introduction-to-jpa-using-spring-boot-data-jpa)

|Pre-JPA Approach|JPA Approach|
|---|--|
|**Object-Relationship Mapping :**<br> i)Column Names mismatch between Objects & DB can't be handled<br> ii)Multiple classes are mapped to single table using **inheritance** <br> |Mapping Column Names directly between Objects & DB through <br>**i)Entities**<br> **ii)Attributes** <br>Ex:**@Inheritance(strategy = InheritanceType.SINGLE_TABLE)**|
|Relationship between tables differs between object & Db tables. Ex: Many-to-Many mapping |Mapping Column Names directly between Objects & DB through **Relationship**|
|**Working:** <br> It requires the following operations to be performed by us  <br>i)Setting Parameters to a Query <br>ii)Liquidation of results from Query<br>|Its automatically handled by JPA|
|**Disadvantages :**<br> i)Writing Complex Queries while joining multiple tables<br>ii)Changes in database design|Its automatically handled by JPA|

**JPA Vs Hibernate:**(https://www.java2novice.com/java_interview_questions/orm-jpa-hibernate/)

|JPA|Hibernate|
|--|--|
|JPA are specifications of ORM|Hibernate is an implementation of ORM|
|Its one step above Hibernate|Hibernate can use Spring JPA interface|

**Components of JPA:**

|Component Name|Explanation|
|---|--|
|i)Entity Manager|Manages Entities defined in the project|
|ii)Java Persistence Query Language(JPQL)|Write search queries against Entities|
|iii)Criteria API|Database Search|             

**Annotations:**
<table>
<tr>
<td>

**Entities & Attributes:**

|Annotation Name|Usage|
|--|--|
|@Entity|Declared a Model class as an Entity|
|@Table(name="customTableName")|Providing Custom Table Name|
|@Id|Primary Key||
|@GeneratedValue|AutoIncrement|
|@GeneratedValue(strategy = GenerationType.AUTO)|AutoIncrementing logic is choosen by JPA(Default:Sequence type))|
|@GeneratedValue(strategy = GenerationType.Identity)|AutoIncrementing logic is choosen by DB,Low Performance|


</td>
<td>

**Relationship:**

|Annotation Name|Usage|
|--|--|
|@OneToOne|Self-Explanatory|
|@OneToMany|Self-Explanatory|
|@ManyToOne|Self-Explanatory|
|@ManyToMany(mappedBy="")|Self-Explanatory|

</td>
</tr>
</table>

**Operations to be performed by JPA:**

**Writing Data:**
|Goal |Steps|
|--|--|
|1 Table with DB generated Primary Key |<table><tr><td>**Step 1:** In DB Table,Make Primary Key column as Auto-Increment column</td></tr><tr><td>**Step 2:** From DAO layer, don't pass the value to the auto-incremented column </td></tr></table>|
|2 Table with Code generated Primary Key|<table><tr><td> **Step 1:** In DAO Layer</td></tr><tr><td></td></tr></table>|
|3 Inter-related Table with 1 Primary Key & Foreign Key||

**Reading Data:**
|Goal |Steps|
|--|--|
|||