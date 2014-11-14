The Crater Dog Technologies™ _Java Collection Framework_ contains a set of traditional style Java primitive collection classes that are used to implement the underlying functionality required by the _Java Collection Framework_ classes. These primitive classes implement the normal interfaces defined in the `java.util` package. However, they have been optimized to provide better space-time tradeoffs than their counterparts in the `java.util` package. In some cases there are no counterparts that exist.

#### `DynamicArray<E>`
The standard `java.util.ArrayList<E>` collection class provides very good performance for random access usage. It has a couple limitations however:
 1. The underlying array has an arbitrary size and is scaled up by 50% as the number of elements in the list increases. This means that the resizing is not as efficient as it could be.
 2. Once the underlying array has scaled up, it never (automatically) scales back down again as elements are removed.

The `craterdog.collections.primitives.DynamicArray<E>` class addresses these issues without affecting the overall performance for random access usage. Instead of scaling linearly, the size is always a factor of two with a minimum size of 16. Each time the dynamic array needs more space it doubles in size. When the number of used slots in the dynamic array drops below 1/4th the size of the array, the size is halved.

#### `HashTable<K, V>`
The standard `java.util.HashMap<K, V>` collection class provides fairly good performance for random access usage. But it also has a couple limitations:
 1. The hash function that it uses on the keys is not a true universal hash function and it also is not as fast as it could be.
 2. The number of buckets is never scaled back down once elements have been removed from the hash map.

The `craterdog.collections.primitives.HashTable<K, V>` class addresses these issues without affecting the overall performance for random access usage. As with the `DynamicArray<E>`, the `HashTable<K, V>` class has an initial (and minimum) size of 16 buckets and doubles the number of buckets each time it scales up. It also automatically scales down by halving the number of buckets when the elements drops below 1/4th the number of buckets. The biggest performance increase is gotten by using a true universal hash function that provides a very good random distribution of keys among the buckets no matter how bad the hash function of the key objects is. This hash function uses only shift operations making it an order of magnitude faster than mod based hash functions.  See the description of the `UniversalHashFunction` class below for more details.

#### `Link<T>`
TBD

#### `LinkedList<E>`
TBD

#### `RandomizedTree<E>`
TBD

#### `UniversalHashFunction`
TBD
