The goal of this library is to make it possible for you to write queries without error-prone and hard to refactor string concatenations.

To achieve this goal, the <i>TypeSafeQueryBuilder</i> makes use of proxies. You simply use the methods on these proxies together with the query object to build a query. Doing this, you can make use of the standard content assist available in all good development tools. Besides the content assist, the compiler will also complain when non-compiling code is written, or when code was refactored and the query wasn't. If this doesn't make sense, don't worry, simply start reading the [getting started](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Getting-started) page and go from there.

These are the topics available on this wiki:

Main topics
* [Getting started](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Getting-started)
* [Joining entities](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Joining-entities)
* [Restricting the search results](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Restricting-the-search-results)
* [Selecting the relevant data](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Selecting-the-relevant-data)
* [Grouping data](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Grouping-data)
* [Sorting data](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Sorting-data)

Additional topics
* [Functions](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Functions)
* [Joining: with](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Joining-With) (advanced)
* [Joining: <i>JoinType.None</i>](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Joining:-JoinType.None) (advanced)
* [Restrictions (technical)](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Restrictions:-method-names) (advanced)
* [Subqueries](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Subquerying)
* [What if I really really need custom hql?](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/_new?wiki[name]=Custom%20HQL)