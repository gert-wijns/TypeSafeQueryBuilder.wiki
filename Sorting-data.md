Sorting values can be done by using the <i>`ordreBy()`</i> method and subsequently calling the <i>`desc(...)`</i> or <i>`asc(...)`</i> methods. These methods can be chained.

```java
Person person = query.from(Person.class);
query.selectValue(person.getName());
query.selectValue(person.getAge());

query.orderBy().desc(person.getName()).
                 asc(person.getAge());

hqlQuery.getHql() would yield => 
"select hobj1.name, hobj1.age from Person hobj1 order by hobj1.name desc, hobj1.age"
```

This concludes the basic introduction, check out the additional topics on the [homepage](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki) for more information.