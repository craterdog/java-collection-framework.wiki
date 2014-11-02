## Release 3.3 (November 2014)
The `craterdog.collections.List` and `craterdog.collections.Map` classes used as their underlying implementation the `java.util.ArrayList`, `java.util.LinkedList`, and `java.util.HashMap` classes. Performance testing showed that the `java.util.LinkedList` class almost never outperforms the `java.util.ArrayList` class and that the performance of the `java.util.ArrayList` and `java.util.HashMap` could be improved by around 5% if rewritten. The following primitive collection classes were added to the existing `RandomizedTree` primitive collection in the `craterdog.collections.primitive` package:

 * `DynamicArray` (implements `java.util.List`)
 * `HashTable` (implements `java.util.Map`)
 * `Link` (implements a simple linked list)

The implementations have been optimized for performance and are used to implement the higher level Crater Dog collections.  We will continue to optimize them over time to get even better performance out of them which should pass on the performance improvements to the higher level collections.

## Release 3.0 (October 2014)
 * This is the first stable release of the `java-collections-framework` project.