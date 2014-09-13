The <i>`query.groupBy(val)`</i> returns a TypeSafeValue which can be used to reduce the amount of code you need to write.

```java
Building building = query.from(Building.class);
query.select(query.groupBy(building.getConstructionDate()).select());
query.select(query.groupBy(building.getStyle()).select());

=> "select hobj1.constructionDate, hobj1.style
    from Building hobj1
    group by hobj1.constructionDate, hobj1.style"
```