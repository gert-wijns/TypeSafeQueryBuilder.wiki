In an hql, joins can be filtered in the join declaration using the <i>`with`</i> literal.
This is also supported by the use of <i>`query.joinWith(entity)`</i>.

Though, before you get all exited, hql doesn't allow using any other entity in these restrictions than the joined entity. This dramatically reduces the usefulness of this feature.

```java
Person parent = query.from(Person.class);

Relation childRelation = query.join(parent.getChildRelations());
Person child = childRelation.getChild();
query.joinWith(child).where(child.getName()).eq("Bob");

=> "from Person hobj1 
    join hobj1.childRelations hobj2 
    join hobj2.child hobj3 with hobj3.name = :np1"
params [np1="Bob"]
```