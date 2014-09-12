To select a single value it doesn't make sense to make use of a result dto.
In such a case, use <i>`query.select(value)`</i>.

```java
Person person = query.from(Person.class);
query.select(person);

=> "select hobj1 from Person hobj1"
```

To select an array of values, use the <i>`query.select(value)`</i> method multiple times. There is no reason to use this method of value selection though.

```java
Person person = query.from(Person.class);
query.select(person.getId());
query.select(person.getName());

=> "select hobj1.id, hobj1.name from Person hobj1"
```