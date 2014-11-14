## Abstractions
The framework itself is implemented using a set of abstract classes that implement the interfaces defined above. For a more detailed view of the model below, click [here](https://raw.githubusercontent.com/craterdog/java-collection-framework/master/docs/images/Abstractions.png).

![Java Collection Abstractions](https://github.com/craterdog/java-collection-framework/blob/master/docs/images/AbstractionsOverview.png)

#### `Collection<E>`
This abstract class provides default implementations for many of the methods defined in the `Accessible<E>` interface. Concrete subclasses may override some of these methods with implementation specific methods that
are optimized for the particular implementation. This abstract class implements the following methods:
 * `int	addElements(E[] elements)`
 * `int	addElements(java.lang.Iterable<? extends E> elements)`
 * `boolean containsAllElementsIn(java.lang.Iterable<? extends E> collection)`
 * `boolean containsAnyElementsIn(java.lang.Iterable<? extends E> collection)`
 * `boolean equals(java.lang.Object object)`
 * `int hashCode()`
 * `boolean isEmpty()`
 * `Iterator<E> iterator()`
 * `int removeElements(E[] elements)`
 * `int removeElements(java.lang.Iterable<? extends E> elements)`
 * `void toArray(E[] array)`
 * `java.lang.String toString()`
 * `java.lang.String toString(java.lang.String indentation)`

#### `OrderedCollection<E>`
This abstract class extends the default implementations provided by the `Collection<E>` abstract class by providing additional implementations for many of the methods defined in the `Ordered<E>` interface. Again, concrete subclasses may override some of these methods with implementation specific methods that are optimized for the particular implementation. This abstract class implements the following methods:
 * `boolean addElement(E element)`
 * `boolean containsElement(E element)`
 * `Iterator<E> createDefaultIterator()`
 * `int getNumberOfElements()`
 * `void removeAllElements()`
 * `boolean removeElement(E element)`

#### `SortableCollection<E>`
This abstract class also extends the default implementations provided by the `Collection<E>` abstract class by providing additional implementations for many of the methods defined in the `Sortable<E>` interface. As above, concrete subclasses may override some of these methods with implementation specific methods that are optimized for the particular implementation. This abstract class implements the following methods:
 * `void sortElements(java.util.Comparator<? super E> comparator)`
 * `void sortElements(Sorter<E> sorter, java.util.Comparator<? super E> comparator)`

#### `Comparator<E>`
TBD

#### `Sorter<E>`
TBD

#### `Iterator<E>`
TBD

#### `Manipulator<E>`
TBD

