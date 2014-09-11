The goal of this library is to make it possible for you to write queries without error-prone and hard to refactor string concatenations.

To achieve this goal, the <i>TypeSafeQueryBuilder</i> makes use of proxies. You simply use the methods on these proxies together with the query object to build a query. Doing this, you can make use of the standard content assist available in all good development tools. Besides having content assist, the compiler will also complain when non-compiling code is written, or when code was refactored and the query wasn't. 

For an overview of the available functionality, see [Functionality overview](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Functionality-overview).<br>
The rest of this page will be a basic tutorial to get started.

### Setup
To obtain a query, create a <i>TypeSafeQueryDao</i> with the hibernate sessionFactory and call the <i>`createQuery()`</i> method on it. 

```java
TypeSafeQueryDao dao = new TypeSafeQueryDaoImpl(sessionFactory); // probably injected
TypeSafeRootQuery query = dao.createQuery();
```

To list the query results, call the <i>`doQuery(TypeSafeRootQuery query)`</i> method available on the <i>TypeSafeQueryDao</i>.

```java
// build useful query and then use doQuery to list the results:
List<InterestingData> results = dao.doQuery(query);
```

### From clause
To query <i>from</i> an entity, use the <i>`from(Class<?> entityClass)`</i> method on the <i>query</i>. This will return a proxy of the entityClass to continue building the query.

```java
Person person = query.from(Person.class); // would select people

=> "from Person hobj1" // Note: automatic unique alias provided
```

See also:
- TODO: list of pages

### Select clause
There is a wide range of select options for various cases. This example will deal with selecting a subset of entity properties into a dto.

To select data into a dto, create a dto proxy using the <i>`select(Class<?> dtoClass)`</i> method on the <i>query</i>. This will return a proxy of the dtoClass which will capture the invoked setters and bind the selected data. When the query result is processed, these bindings will be used to fill the result dtos.

```java
PersonDto personDto = query.select(PersonDto.class); // proxy instance of dto class
personDto.setPersonAge(person.getAge()); // select person age into the personAge property

=> "select hobj1.age as personAge from Person hobj1"
```

See also:
- TODO: list of pages

### Where clause
