The goal of this library is to make it possible for you to write queries without error-prone and hard to refactor string concatenations.

To achieve this goal, the <i>TypeSafeQueryBuilder</i> makes use of proxies. You simply use the methods on these proxies together with the query object to build a query. Doing this, you can make use of the standard content assist available in all good development tools. Besides having content assist, the compiler will also complain when non-compiling code is written, or when code was refactored and the query wasn't. 

For an overview of the available functionality, see [Functionality overview](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Functionality-overview). The rest of this page will be a basic tutorial to get started. Basic knowledge of HQL is required to understand the examples and functionality overview.

### Setup
To obtain a query, create a <i>TypeSafeQueryDao</i> with the hibernate sessionFactory and call the <i>`createQuery()`</i> method on it. 

```java
TypeSafeQueryDao dao = new TypeSafeQueryDaoImpl(sessionFactory);
TypeSafeRootQuery query = dao.createQuery();
```

To list the query results, call the <i>`doQuery(TypeSafeRootQuery query)`</i> method available on the <i>TypeSafeQueryDao</i>.

```java
// build useful query and then use doQuery to list the results:
List<InterestingData> results = dao.doQuery(query);
```

### From clause
To query <i>from</i> an entity, use the <i>`query.from(Class<?> entityClass)`</i> method. This will return a proxy of the entityClass to continue building the query.

```java
Person person = query.from(Person.class); // would select people

=> "from Person hobj1" // Note: automatic unique alias provided
```

See also:
- Defining multiple from clauses in a single query
- Specifying a custom HQL alias

### Select clause
There is a wide range of select options for various cases. This example will deal with selecting a subset of entity properties into a dto.

To select data into a dto, create a dto proxy using the <i>`query.select(Class<?> dtoClass)`</i> method. This will return a proxy of the dtoClass to which data of the entity can be set using a setter of the dto proxy with a getter of the entity proxy. Note: calling the setter and getter will only bind the property to be selected into the dto. The value is only available after listing the query results.

```java
PersonDto personDto = query.select(PersonDto.class); // proxy instance of dto class
personDto.setPersonAge(person.getAge()); // select person age into the personAge property

=> "select hobj1.age as personAge from Person hobj1"
```
See also:
- Selecting hql function values
- Selecting custom hql values
- Selecting an object or object[] like with session.list()
- Selecting a second set of data to merge into the result
- Selecting a collection into the dto
- Selecting a value of a different type with a transformer

### Where clause
To specificy the where clause of a query, start by using the <i>`query.where(property)`</i> method. Depending on the property type, a list of relevant methods to build the restriction will be available. For example: using a Date as property, it is possible to check if the date is not before some other date while this check would not be available when using a Number property.

```java
query.where(person.getAge()).gt(50)

=> "from Person hobj1 where hobj1.age > :np1" [np1=50]
```

Adding more <i>`and`</i> restrictions and grouping <i>`or`</i> restrictions is covered in the functionality overview.

See also:
- Chaining restrictions
- Creating restriction groups
- Holding on to a restriction to query twice with altered restriction

### Join clause
Entities can be joined by using the <i>`query.join(...)`</i> methods.
Additionally, entities may also be joined implicitely by using the getter method of an entity proxy.
It is only possible to obtain a proxy of a collection relation by using the <i>`join(...)`</i> methods.

```java
Person parent = query.from(Person.class);

Relation childRelation = query.join(parent.getChildRelations()); // obtains a proxy of a collection element
Person child = childRelation.getChild(); // implicit join, obtains a proxy of a direct getter

=> "from Person hobj1 join hobj1.childRelations hobj2 join hobj2.child hobj3"
````
See also:
- Details about JoinType.Default (implicit joinType resolution)
- Details about left joining
- HQL joining with

### Order By clause
Sorting values can be done by using the <i>`query.orderBy()`</i> method and subsequently calling the <i>`desc(...)`</i> or <i>`asc(...)`</i> methods. These methods can be chained to sort by multiple values.

```java
query.orderBy().desc(person.getName()).
                 asc(person.getAge());

=> "from Person hobj1 order by hobj1.name desc, hobj1.age"
```
See also:
- Ordering by a selection result dto field (functional sorting)

### Group By clause
Grouping values can be done by using the <i>`query.groupBy(...)`<i> method.

```java
PersonDto personDto = query.select(PersonDto.class);
personDto.setPersonAge(person.getAge());
query.groupBy(person.getAge());

=> "select hobj1.age as personAge from Person hobj1 group by hobj1.age"
```

See also:
- Using the result of a group by to select
