Restriction chaining

```java
Person person = query.from(Person.class);

query.where(person.getAge()).lt(20).
        and(person.getName()).startsWith("Alex");

=> "from Person hobj1 
    where hobj1.age < :np1 
      and hobj1.name like :np2"
params [np1=20, np2="Alex%"]
```