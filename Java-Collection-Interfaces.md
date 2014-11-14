The _Java Collection Framework_ is loosely coupled via a set of interfaces that define specific aspects
of behavior for the collection classes that make up the framework. For a more detailed view of the model below, click [here](https://raw.githubusercontent.com/craterdog/java-collection-framework/master/docs/images/Interfaces.png).

![Java Collection Interfaces](https://github.com/craterdog/java-collection-framework/blob/master/docs/images/InterfacesOverview.png)

#### `Iteratable<E>`
This interface is supported by all collections and allows them to be iterated through without knowledge of the underlying structure of the collection. It defines the following methods:
 * `Iterator<E> createDefaultIterator()`
 * `boolean isEmpty()`
 * `int getNumberOfElements()`
 * `void removeAllElements()`
 * `void toArray(E[] array)`
 * `String toString()`
 * `String toString(String indentation)`

Note, this interface extends the standard `java.lang.Iterable<E>` interface allowing all of the collections in the _Java Collection Framework_ to integrate with the Java language constructs that support it.

#### `FIFO<E>`
This interface is supported by the collections that allow their elements to be accessed in _first in first out_ (FIFO) order. It defines the following methods:
 * `void addElementToTail(E element)`
 * `E getHeadElement()`
 * `E removeElementFromHead()`

This interface extends the `Iteratable<E>` interface and includes all of its methods as well.

#### `LIFO<E>`
This interface is supported by the collections that allow their elements to be accessed in _last in first out_ (LIFO) order. It defines the following methods:
 * `void pushElementOnTop(E element)`
 * `E getTopElement()`
 * `E popElementOffTop()`

This interface extends the `Iteratable<E>` interface and includes all of its methods as well.

#### `Accessible<E>`
This interface is supported by the collections that allow _random_ access to its elements. It defines the following methods:
 * `boolean containsElement(E element)`
 * `boolean containsAllElementsIn(java.lang.Iterable<? extends E> elements)`
 * `boolean containsAnyElementsIn(java.lang.Iterable<? extends E> elements)`
 * `boolean addElement(E element)`
 * `int addElements(E[] elements)`
 * `int addElements(java.lang.Iterable<? extends E> elements)`
 * `boolean removeElement(E element)`
 * `int removeElements(E[] elements)`
 * `int removeElements(java.lang.Iterable<? extends E> elements)`

This interface extends the `Iteratable<E>` interface and includes all of its methods as well.

#### `Ordered<E>`
This interface is supported by the collections that automatically order their elements using a specific comparison mechanism defined by a class that implements the `java.util.Comparator<E>` interface. It defines the following methods:
 * `java.util.Comparator<? super E> getComparator()`

This interface extends the `Iteratable<E>` interface and includes all of its methods as well.

#### `Sortable<E>`
This interface is supported by the collections that allow their elements to be sorted in arbitrary ways. By default, the elements will be in the order in which they were added to the collection. This interface defines the following methods:
 * `Manipulator<E> createDefaultManipulator()`
 * `void sortElements(java.util.Comparator<? super E> comparator)`
 * `void sortElements(Sorter<E> sorter, java.util.Comparator<? super E> comparator)`

This interface extends the `Iteratable<E>` interface and includes all of its methods as well.

#### `Indexed<E>`
This interface is supported by the collections that allow their elements to be accessed using numeric indexes. The indexes are ordinal-based rather than zero-based. This interface defines the following methods:
 * `int getIndexOfElement(E element)`
 * `E getElementAtIndex(int index)`
 * `Indexed<? super E> getElementsInRange(int firstIndex, int lastIndex)`
 * `void insertElementBeforeIndex(E element, int index)`
 * `void insertElementsBeforeIndex(java.lang.Iterable<? extends E> elements, int index)`
 * `E replaceElementAtIndex(E element, int index)`
 * `E removeElementAtIndex(int index)`
 * `Indexed<? super E> removeElementsInRange(int firstIndex, int lastIndex)`

This interface extends the `Iteratable<E>` interface and includes all of its methods as well.

#### `Associative<K, V>`
This interface is supported by the collections that allow their elements to be accessed using arbitrary typed indexes. The indexes are the _keys_ in the key-value pairs managed by the collections. This interface defines the following methods:
 * `V getValueForKey(K key)`
 * `Iteratable<? super K> getKeys()`
 * `Iteratable<? super V> getValues()`
 * `Iteratable<Association<K, V>> getAssociations()`
 * `void associateKeyWithValue(K key, V value)`
 * `V removeValueForKey(K key)`

This interface extends the `Iteratable<E>` interface where the type for `E` is `Association<K, V>` and includes all of its methods as well.