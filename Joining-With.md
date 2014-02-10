<u>Adding a with restriction to the join</u>

To add a restriction directly on the join, hql allows the use of the <i>with</i> clause.
A <i>with</i> clause can be added by getting the join data from the query with the joined entity
and calling the <i>`with(...)`</i> methods on it.

```java
Person parent = query.from(Person.class);

Relation childRelation = query.join(parent.getChildRelations());
Person child = query.join(childRelation.getChild());

TypeSafeQueryJoin<Person> childJoin = query.getJoin(child);
childJoin.with(child.getName()).eq("Bob");

hqlQuery.getHql() would yield => 
"from Person hobj1 join hobj1.childRelations hobj2 join hobj2.child hobj3 with hobj3.name = ?"
with params ["Bob"]
```

The restrictions which can be applied dircectly on the joins are unfortunantly not that extensive. Hibernate only allows references to the entity being joined, or params. Hibernate will not allow comparing properties of an entity which was joined earlier in the same from statement. Nevertheless, the restrictions API in the <i>TypeSafeQueryBuilder</i> is the same as when adding restrictions to the where part of the query. If you didn't read about restrictions yet, visit [Filtering entities](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Filtering-entities) for more information.
