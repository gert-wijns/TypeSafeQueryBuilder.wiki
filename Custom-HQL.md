<u>What if I really really need custom hql?</u>

There will be times when you can't express everything you need using the <i>TypeSafeQueryBuilder</i>.
When that time comes, you can still inject hql directly into the query. This is of course not recommended, so only do this when there is no other option!

Make use of the <i>CustomTypeSafeValue</i> to inject custom hql into the query. If you provide values, make sure to also provide the <i>?</i>s.

Some of functions available on <i>`query.function()`</i> make use of custom type safe values for example (see [functions](https://github.com/gert-wijns/TypeSafeQueryBuilder/blob/master/src/main/java/be/shad/tsqb/values/TypeSafeValueFunctions.java)).