<u>About the JoinType.None</u>

<i>JoinType.None</i> is not an actual join type in hql, so why was it added?
Let's first look at the difference if a regular join or this jointype is used:
```java
Relation relation = query.from(Relation.class);
Person parent = query.join(relation.getParent());

query.where(parent.getId()).eq(1L);

hqlQuery.getHql() would yield => 
from Relation hobj1 join hobj1.parent hobj2 where hobj2.id = ?
With params [1]
```
In comparison, using the <i>JoinType.None</i>:
```java
Relation relation = query.from(Relation.class);
Person parent = query.join(relation.getParent(), JoinType.None);

query.where(parent.getId()).eq(1L);

hqlQuery.getHql() would yield => 
from Relation hobj1 where hobj1.parent.id = ?
With params [1]
```
Hibernate has the <i>ParentId</i> available on the Relation table, so the join is not required in order to select the relations of a certain parent. 

So why don't we just forget about the join and create the where as follows?
```java
query.where(relation.getParent().getId()).eq(1L);
```
This is not possible because the proxies created by the <i>TypeSafeQueryBuilder</i> don't allow method chaining and it was implemented this way to offer better validations.

