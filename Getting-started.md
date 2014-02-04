<u>Obtaining a TypeSafeQuery</u>

To obtain a query, call the <i>`createQuery()`</i> method on a <i>TypeSafeQueryHelper</i>.

```java
TypeSafeQueryHelper helper = new TypeSafeQueryHelperImpl(sessionFactory); // probably injected
TypeSafeRootQuery query = helper.createQuery();
```

<u>Querying an entity</u>

To query an entity, simply call the <i>`from(Class<?> entityClass)`</i> method on a <i>TypeSafeRootQuery</i> instance. This will return a proxy of the entityClass to continue building the query.

```java
Person person = query.from(Person.class); // would select people
```

<u>Converting the query object to hql</u>

To convert a query object to hql, call the <i>`toHqlQuery()`</i> method on the query.

```java
HqlQuery hqlQuery = query.toHqlQuery(); // would convert the query to hql

hqlQuery.getHql() would yield => 
" from Person hobj1"
```
[Next: How to join entities](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Joining-entities)
