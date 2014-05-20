Example of some selection possibilities.

```java
Town town = query.from(Town.class);

// subquery to select the inhabitants count        
TypeSafeSubQuery<Long> cntInhabitantsSQ = query.subquery(Long.class);
Person inhabitant = cntInhabitantsSQ.from(Person.class);
cntInhabitantsSQ.where(inhabitant.getTown().getId()).eq(town.getId());
cntInhabitantsSQ.select(cntInhabitantsSQ.function().count());

// subquery to select the newest building
TypeSafeSubQuery<Date> maxBuildingDateSQ = query.subquery(Date.class);
Building building = maxBuildingDateSQ.from(Building.class);
maxBuildingDateSQ.where(building.getTown().getId()).eq(town.getId());
maxBuildingDateSQ.select(maxBuildingDateSQ.function().max(building.getConstructionDate()));

// Selecting a subquery result into a dto field
dto.setInhabitants(cntInhabitantsSQ.select());

//Selecting a result into a nested dto field
dto.getNestedDto().setOldestBuildingConstructionDate(maxBuildingDateSQ.select());

// Selecting a result from a nested field into a nested dto field
dto.getNestedDto().setLattitude(town.getGeographicCoordinate().getLattitude());

// Selecting a function value into a dto field
dto.setName(query.function().upper(town.getName()).select());

// these selections would yield the following hql:
select 
    (select count(*) from Person hobj2 where hobj2.town.id = hobj1.id) as inhabitants, 
    (select max(hobj4.constructionDate) from Building hobj4 where hobj4.town.id = hobj1.id) 
         as nestedDto_oldestBuildingConstructionDate,
    hobj1.geographicCoordinate.lattitude as nestedDto_lattitude, 
    upper(hobj1.name) as name 
from Town hobj1
```


