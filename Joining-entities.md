<u>Joining entities</u>

Entities can be joined by using the <i>`join(...)`</i> methods available on the <i>TypeSafeQuery</i>.
Additionally, entities may also be joined implicitely by using the getter method of an entity proxy.
It is only possible to obtain a proxy of a collection relation by using the <i>`join(...)`</i> methods.

```java
Person parent = query.from(Person.class);

Relation childRelation = query.join(parent.getChildRelations()); // obtains a proxy of a collection element
Person child = childRelation.getChild(); // implicit join, obtains a proxy of a direct getter

hqlQuery.getHql() would yield => 
"from Person hobj1 join hobj1.childRelations hobj2 join hobj2.child hobj3"
````
<u>Explicit joining</u>

When using the join methods with a join type, all the regular join options of hibernate are available.
```java
Person parent = query.from(Person.class);

Relation childRelation = query.join(parent.getChildRelations(), JoinType.Leftfetch);

hqlQuery.getHql() would yield => 
"from Person hobj1 left join fetch hobj1.childRelations hobj2"
```

<u>Implicit joining</u>

When an entity was implicitely joined, the <i>`JoinType.Default`</i> will be used. This jointype is
not available in hibernate. It is a jointype which will be resolved when the query is being converted to an HqlQuery. The jointype will be resolved as follows:
* <i>`JoinType.None`</i> when the only used property of the joined entity is its identifier property, this jointype will ommit the join from the hql query, and use a nested property path instead. The identifier is free because it is available on the parent table, so the join is not necessary.
    * Note: The identifier property is based on information available from hibernate. It is not hardcoded on <i>ìd</i>.
* <i>`JoinType.Inner`</i> otherwise, this is the default inner join known in hibernate/sql.

```java
Relation relation = query.from(Relation.class);

a) query.where(relation.getParent().getName()).startsWith("Sam"); // implicit join on parent
yields => "from Relation hobj1 join hobj1.parent hobj2 where hobj2.name like ?" with params ["Sam%"]

b) query.where(relation.getParent().getId()).eq(1L); // implicit join, but only the identifier is used
yields => "from Relation hobj1 where hobj1.parent.id = ?" with params [1]
```

<u>Adding a with restriction to the join</u>

Hql allows specifying filters directly on the join through the use of the <i>with</i> clause. It is useful because it can generate better queries in some cases. See [Joining: with](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Joining-With) to learn more about how to use this in the <i>TypeSafeQueryBuilder</i>. It is possible to create queries without making use of the with restrictions, so this information is optional.

[Next: How to filter entities](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Filtering-entities)
