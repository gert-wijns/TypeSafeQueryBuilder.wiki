Call <i>`query.from(entityClass)`</i> multiple times to create a query with multiple from clause elements.

Can be used when manual join is required because no property path is available.

```java
Person person = query.from(Person.class);
Town town = query.from(Town.class);

query.where(person.getTown().getId()).eq(town.getId());

=> "from Person hobj1, Town hobj2 where hobj1.town.id = hobj2.id"
```