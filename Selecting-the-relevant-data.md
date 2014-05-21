<u>Selecting specific data into dtos</u>

To select the queried results into dtos, first call the <i>`select(Class<?> dtoClass)`</i> on the <i>TypeSafeRootQuery</i>. Doing this will provide a proxy instance of the dtoClass. This proxy will capture the invoked setters and bind the set data to the alias of the setter. When the query is executed, use the <i>ResultTransformer</i> available on the <i>HqlQuery</i> obtained by calling
<i>`query.toHqlQuery()`</i> to automatically convert the tuples into instances.

The set values can be entity properties, [subquery](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Subquerying) values or [function](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Functions) values.

```java
Person person = query.from(Person.class);
PersonDto personDto = query.select(PersonDto.class); // proxy instance of dto class
personDto.setPersonAge(person.getAge());
personDto.setThePersonsName(person.getName()); // selects the name into thePersonName of personDtos

hqlQuery.getHql() would yield => 
"select hobj1.age as personAge, hobj1.name as thePersonsName from Person hobj1"
```
<u>Selecting values without using dtos</u>

When simply querying single values, it would be inconvenient to have to make use of the dto class selection method. For this case, and when it is not desired to select into a dto, it is possible to call <i>`selectValue(Object obj)`</i> on the TypeSafeRootQuery. This method may be called as many times as desired and will generate a select statement without aliases.

```java
Person person = query.from(Person.class);
query.selectValue(person.getName());
query.selectValue(person.isMarried());

hqlQuery.getHql() would yield => 
"select hobj1.name, hobj1.married from Person hobj1"
```
More advanced information about selecting can be found at [Advanced selection binding](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Advanced-selection-binding).

[Next: Grouping data](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Grouping-data)
