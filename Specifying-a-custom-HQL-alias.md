The entities in a TypeSafeQuery automatically get an HQL alias. It is possible to set them yourself by using <i>`query.setHqlAlias(entity, "alias")`</i>.

Can be used when working in conjunction with another framework which requires specific hql aliases.

```java
Person person = query.from(Person.class);
Town town = person.getTown();

query.setHqlAlias(person, "p");
query.setHqlAlias(town, "t");

=> "from Person p join p.town t"
```