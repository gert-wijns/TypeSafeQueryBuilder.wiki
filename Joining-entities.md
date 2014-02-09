<u>Joining entities</u>

To join entities, use the <i>`join(...)`</i> methods available on the <i>TypeSafeQuery</i>.

```java
Person parent = query.from(Person.class);

Relation childRelation = query.join(parent.getChildRelations()); // obtains a proxy of a collection element
Person child = query.join(childRelation.getChild()); // obtains a proxy of a direct getter

hqlQuery.getHql() would yield => 
"from Person hobj1 join hobj1.childRelations hobj2 join hobj2.child hobj3"
````
<u>Specifying the join type</u>

The default join type is a normal <i>inner join</i>. Other join types are are possible by adding the join type to the join call.
```java
Person parent = query.from(Person.class);

Relation childRelation = query.join(parent.getChildRelations(), JoinType.Leftfetch);

hqlQuery.getHql() would yield => 
"from Person hobj1 left join fetch hobj1.childRelations hobj2"
```
Most of the JoinTypes are self explanatory. The <i>JoinType.None</i> is special though. See [Joining: <i>JoinType.None</i>](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Joining:-JoinType.None) to learn more about its use. You can create queries without using this JoinType, so this information is optional.

<u>Adding a with restriction to the join</u>

Hql allows specifying filters directly on the join through the use of the <i>with</i> clause. It is useful because it can generate better queries in some cases. See [Joining: with](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Joining-With) to learn more about how to use this in the <i>TypeSafeQueryBuilder</i>. It is possible to create queries without making use of the with restrictions, so this information is optional.

[Next: How to filter entities](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Filtering-entities)
