<u>Joining entities</u>

To join entities, use the <i>`join(...)`</i> methods available on the <i>TypeSafeQuery</i>.

```java
TypeSafeRootQuery query = createQuery();
Person parent = query.from(Person.class);

Relation childRelation = query.join(parent.getChildRelations()); // obtains a proxy of a collection element
Person child = query.join(childRelation.getChild()); // obtains a proxy of a direct getter

hqlQuery.getHql() would yield => 
"from Person hobj1 join hobj1.childRelations hobj2 join hobj2.child hobj3"
````
<u>Specifying the join type</u>

The default join type is a normal <i>inner join</i>. Other join types are are possible by adding the join type to the join call.
```java
TypeSafeRootQuery query = createQuery();
Person parent = query.from(Person.class);

Relation childRelation = query.join(parent.getChildRelations(), JoinType.Leftfetch);

hqlQuery.getHql() would yield => 
"from Person hobj1 left join fetch hobj1.childRelations hobj2"
```

<u>Adding a with restriction to the join</u>

To add a restriction directly on the join, hql allows the use of the <i>with</i> clause.
A <i>with</i> clause can be added by getting the join data from the query with the proxy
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

The restrictions which can be applied on the joins is (almost) identical to the restrictions which can be applied on a query. To learn more about adding restrictions, read the next topic.

[Next: How to filter entities](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Filtering-entities)

