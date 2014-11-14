The Crater Dog Technologies™ _Java Collection Framework_ contains a set of traditional style Java primitive collection classes that are used to implement the underlying functionality required by the _Java Collection Framework_ classes. These primitive classes implement the normal interfaces defined in the `java.util` package. However, they have been optimized to provide better space-time tradeoffs than their counterparts in the `java.util` package. In some cases there are no counterparts that exist.

![Java Collection Classes](https://github.com/craterdog/java-collection-framework/blob/master/docs/images/PrimitivesOverview.png)

#### `DynamicArray<E>`
The standard `java.util.ArrayList<E>` collection class provides very good performance for random access usage. It has a couple limitations however:
 1. The underlying array has an arbitrary size and is scaled up by 50% as the number of elements in the list increases. This means that the resizing is not as efficient as it could be.
 2. Once the underlying array has scaled up, it never (automatically) scales back down again as elements are removed.

The `craterdog.collections.primitives.DynamicArray<E>` class addresses these issues without affecting the overall performance for random access usage. Instead of scaling linearly, the size is always a factor of two with a minimum size of 16. Each time the dynamic array needs more space it doubles in size. When the number of used slots in the dynamic array drops below 1/4th the size of the array, the size is halved.

#### `HashTable<K, V>`
The standard `java.util.HashMap<K, V>` collection class provides fairly good performance for random access usage. But it also has a few limitations:
 1. The hash function that it uses on the keys is not a true universal hash function and it also is not as fast as it could be.
 2. The number of buckets is never scaled back down once elements have been removed from the hash map.
 3. Each bucket is implemented as a linked list which is almost never faster than using a dynamic array.

The `craterdog.collections.primitives.HashTable<K, V>` class addresses these issues without affecting the overall performance for random access usage. As with the `DynamicArray<E>`, the `HashTable<K, V>` class has an initial (and minimum) size of 16 buckets and doubles the number of buckets each time it scales up. It also automatically scales down by halving the number of buckets when the elements drops below 1/4th the number of buckets. The biggest performance increase is gotten by using a true universal hash function that provides a very good random distribution of keys among the buckets no matter how bad the hash function of the key objects is. This hash function uses only shift operations making it an order of magnitude faster than mod based hash functions.  See the description of the `UniversalHashFunction` class below for more details.

#### `Link<T>`
Most linked list implementations hide the actual links from the user's of the list. There are times, however, when it is useful to have direct access to the links themselves. This public class allows for this access and implements the _insertion_ and _deletion_ primitives for a doubly linked list.

#### `LinkedList<E>`
A linked list is rarely, if ever, more efficient than a dynamic array based list and the `java.util.LinkedList` is no exception. It also tries to be more general than a linked list which causes its implementation to be suboptimal. The `craterdog.collections.primitives.LinkedList<E>` primitive collection class addresses these issues and provides a slight performance improvement over the `java.util` version. It also uses the `craterdog.collections.primitives.Link<E>` class which is useful in other contexts. But this the `craterdog.collections.primitives.LinkedList<E>` class is really just provided for completeness.

#### `RandomizedTree<E>`
The standard `java.util` collection classes do not provide a primitive tree implementation.  The `java.util.TreeSet` and `java.util.TreeMap` classes use a red-black tree implementation under-the-covers but it does not give the user the option of allowing duplicate elements. The `craterdog.collections.primitives.RandomizedTree` primitive class implements a generalized binary tree that is self balancing using a randomized approach defined [here](http://algo.inria.fr/seminars/sem96-97/martinez.html). It provides a slightly better performing binary tree than the one used by the standard java collections.

#### `UniversalHashFunction`
The standard universal hash function used by the `java.util` hash based collection classes attempts to do a random distribution based on a sequence of binary shifts and modulus operations. The problem is, that it doesn't really provide a (provably) random distribution and due to the modulus operations takes more time than is really needed. The `craterdog.collections.primitives.UniversalHashFunction` class implements a better (provably) random distribution function following the algorithm defined [here](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=0CB4QFjAA&url=http%3A%2F%2Fwww.mathcs.emory.edu%2F~whalen%2FHash%2FHash_Articles%2FA%2520Reliable%2520Randomized%2520Algorithm%2520for%2520the%2520Closest-Pair%2520Problem%2520(DUPLICATE%2520GROUPING).pdf). This approach is done using binary shift operations exclusively resulting in very fast performance.

