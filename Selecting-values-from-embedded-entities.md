Getting the values of embedded values within an entity requires no additional setup.
Just chain the getters to get the value.

```java
Product product = query.from(Product.class);
query.select(product.getProperties().
    getPlanning().getAlgorithm());

=> "select hobj1.properties.planning.algorithm from Product hobj1"
```