The _Java Collection Framework_ is loosely coupled via a set of interfaces that define specific aspects
of behavior for the collection classes that make up the framework. For a more detailed view of the model below, click [here](https://raw.githubusercontent.com/craterdog/java-collection-framework/master/docs/images/Interfaces.png).

![Java Collection Interfaces](https://github.com/craterdog/java-collection-framework/blob/master/docs/images/InterfacesOverview.png)

#### `Composite`
This interface is provided by the [`java-core-interfaces`](https://github.com/craterdog/java-core-interfaces) project and allows all collections to be turned into canonically formatted strings that handle nesting correctly. It defines the following methods:
 * `String toString()`
 * `String toString(String indentation)`

#### `Sequential<E>`
This interface is also provided by the [`java-core-interfaces`](https://github.com/craterdog/java-core-interfaces) project and is supported by all collections. It allows them to be cursorily inspected and iterated over. It defines the following methods:
 * `java.util.Iterator<E> iterator()`
 * `boolean isEmpty()`
 * `int getNumberOfElements()`
 * `void toArray(E[] array)`

Note, this interface extends the standard `java.lang.Iterable<E>` interface allowing all of the collections in the _Java Collection Framework_ to integrate with the Java language constructs that support it.

#### `Accessible<E>`
This interface is supported by the collections that allow _random_ access to its elements. It defines the following methods:
 * `Iterator<E> createDefaultIterator()`
 * `int getSize()`
 * `boolean containsElement(E element)`
 * `boolean containsAll(java.lang.Iterable<? extends E> elements)`
 * `boolean containsAny(java.lang.Iterable<? extends E> elements)`
 * `int getIndex(E element)`
 * `E getElement(int index)`
 * `Accessible<E> getElements(int firstIndex, int lastIndex)`
 * `void removeAll()`

#### `Dynamic<E>`
This interface is supported by the collections that allow _dynamic_ updates to its elements. It defines the following methods:
 * `boolean addElement(E element)`
 * `int addElements(E[] elements)`
 * `int addElements(java.lang.Iterable<? extends E> elements)`
 * `boolean removeElement(E element)`
 * `int removeElements(E[] elements)`
 * `int removeElements(java.lang.Iterable<? extends E> elements)`

#### `FIFO<E>`
This interface is supported by the collections that allow their elements to be accessed in _first in first out_ (FIFO) order. It defines the following methods:
 * `void addElement(E element)`
 * `E removeElement()`
 * `E getHead()`

#### `LIFO<E>`
This interface is supported by the collections that allow their elements to be accessed in _last in first out_ (LIFO) order. It defines the following methods:
 * `void pushElement(E element)`
 * `E popElement()`
 * `E getTop()`

#### `Ordered<E>`
This interface is supported by the collections that automatically order their elements using a specific comparison mechanism defined by a class that implements the `java.util.Comparator<E>` interface. It defines the following methods:
 * `java.util.Comparator<? super E> getComparator()`

#### `Sortable<E>`
This interface is supported by the collections that allow their elements to be sorted in arbitrary ways. By default, the elements will be in the order in which they were added to the collection. This interface defines the following methods:
 * `Manipulator<E> createManipulator()`
 * `void shuffleElements()`
 * `void sortElements()`
 * `void sortElements(java.util.Comparator<? super E> comparator)`
 * `void sortElements(Sorter<E> sorter, java.util.Comparator<? super E> comparator)`

#### `Indexed<E>`
This interface is supported by the collections that allow their elements to be accessed using numeric indexes. The indexes are ordinal-based rather than zero-based. This interface defines the following methods:
 * `int getIndex(E element)`
 * `E getElement(int index)`
 * `Indexed<E> getElements(int firstIndex, int lastIndex)`
 * `void insertElement(E element, int index)`
 * `void insertElements(java.lang.Iterable<? extends E> elements, int index)`
 * `E replaceElement(E element, int index)`
 * `E removeElement(int index)`
 * `Indexed<E> removeElements(int firstIndex, int lastIndex)`

#### `Associative<K, V>`
This interface is supported by the collections that allow their elements to be accessed using arbitrary typed indexes. The indexes are the _keys_ in the key-value pairs managed by the collections. This interface defines the following methods:
 * `Accessible<K> getKeys()`
 * `Accessible<V> getValues()`
 * `Accessible<Association<K, V>> getAssociations()`
 * `V getValue(K key)`
 * `void setValue(K key, V value)`
 * `V removeValue(K key)`
