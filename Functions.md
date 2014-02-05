<u>Functions</u>

Functions are used in the <i>TypeSafeQueryBuilder</i> as <i>TypeSafeValue</i> builders. 
The available functions can be accessed through the <i>`function()`</i> method on a query.

There is not much more to say about this, so here are some examples:
```java
Person person = query.from(Person.class);

PersonDto dto = query.select(PersonDto.class);
dto.setPersonAge(query.function().max(person.getAge()).select());

hqlQuery.getHql() would yield => 
"select max(hobj1.age) as personAge from Person hobj1"
```

```java
Person person = query.from(Person.class);

PersonDto dto = query.select(PersonDto.class);
dto.setThePersonsName(query.function().coalesce(person.getName()).or("Bert").select());

hqlQuery.getHql() would yield => 
"select coalesce(hobj1.name,?) as thePersonsName from Person hobj1"
```

It is also possible to create the TypeSafeValue instances yourself if your function is not available in the library. See [What if I really really need custom hql?](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/_new?wiki[name]=Custom%20HQL) for more information about that.