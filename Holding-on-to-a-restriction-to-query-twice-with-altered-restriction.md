When you want to do two queries, which are almost identical, then it is possible to hold on to a restriction and modify it to generate a slightly different query.

```java
Person person = query.from(Person.class);

OnGoingTextRestriction nameRes = query.where(person.getName());
nameRes.contains("a");
 => "from Person hobj1 where hobj1.name like :np1" [np1="%a%"]

nameRes.eq("Eve");
 => "from Person hobj1 where hobj1.name = :np1" [np1="Eve"]
```