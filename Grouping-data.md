Grouping by values can be done by using the <i>`groupBy(...)`</i> methods available on the <i>TypeSafeQuery</i>.

```java
Person person = query.from(Person.class);
query.selectValue(person.getName());
query.selectValue(person.getAge());

query.groupBy(person.getName()).
          and(person.getAge()); // can be chained, can also just call groupBy again too

hqlQuery.getHql() would yield => 
"select hobj1.name, hobj1.age from Person hobj1 group by hobj1.name, hobj1.age"
```

[Next: Sorting data](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Sorting-data)