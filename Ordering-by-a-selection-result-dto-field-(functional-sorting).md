To sort the results using one of the result dto properties, use <i>`query.orderBy().desc(dto.getProperty())`</i>. It makes more sense to sort this way because the goal is to sort the result (on database level). As an added benefit, it becomes easier to write code which allows sorting without having to know the details of the query.

```java
Person person = query.from(Person.class);

PersonDto dto = query.select(PersonDto.class);
dto.setThePersonsName(person.getName());

query.orderBy().desc(dto.getThePersonsName());

=> "select hobj1.name as thePersonsName 
    from Person hobj1 
    order by hobj1.name desc"
```