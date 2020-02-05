                                     i)Pre-JPA Vs JPA approach
                                     ii)Hibernate Vs JPA 
                                     iii)Components of JPA

**Pre-JPA Vs JPA :**(https://dzone.com/articles/introduction-to-jpa-using-spring-boot-data-jpa)

|Pre-JPA Approach|JPA Approach|
|---|--|
|**Object-Relationship Mapping :**<br> i)Column Names mismatch between Objects & DB can't be handled<br> ii)Multiple classes are mapped to single table using inheritance |Mapping Column Names directly between Objects & DB through <br>**i)Entities**<br> **ii)Attributes**|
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

