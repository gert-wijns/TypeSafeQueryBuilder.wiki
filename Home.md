The goal of the <i>TypeSafeQueryBuilder</i> is to make it possible for you to write queries without you having to make use of string concatenation.

To achieve this goal, the <i>TypeSafeQueryBuilder</i> makes use of proxies. You simply use the methods on these proxies, toghether with the query object to create a query. Doing this, you can make use of the standard content assist available in all good development tools. Besides the content assist, the compiler will also complain when non-compiling code is written, or when code was refactored and the query should have been refactored too but wasn't. If this doesn't make sense, don't worry, simply start reading the getting started page and go from there.

These are the topics available on this wiki:
* [Getting started](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Getting-started)
* [Joining entities](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Joining-entities)
* [Restricting the search results](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Restricting-the-search-results)
* [Selecting the relevant data](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Selecting-the-relevant-data)
* [Grouping data](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Grouping-data)
* [Sorting data](https://github.com/gert-wijns/TypeSafeQueryBuilder/wiki/Sorting-data)