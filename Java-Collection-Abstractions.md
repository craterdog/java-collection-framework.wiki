The Java Collection Framework itself is implemented using a set of abstract classes that implement the interfaces defined above. For a more detailed view of the model below, click [here](https://raw.githubusercontent.com/craterdog/java-collection-framework/master/docs/images/Abstractions.png).

![Java Collection Abstractions](https://github.com/craterdog/java-collection-framework/blob/master/docs/images/AbstractionsOverview.png)

#### `Collection<E>`
This abstract class provides default implementations for many of the methods defined in the `Accessible<E>` interface. Concrete subclasses may override some of these methods with implementation specific methods that
are optimized for the particular implementation. This abstract class implements the following methods:
 * `boolean isEmpty()`
 * `boolean containsAllElementsIn(java.lang.Iterable<? extends E> collection)`
 * `boolean containsAnyElementsIn(java.lang.Iterable<? extends E> collection)`
 * `int	addElements(E[] elements)`
 * `int	addElements(java.lang.Iterable<? extends E> elements)`
 * `int removeElements(E[] elements)`
 * `int removeElements(java.lang.Iterable<? extends E> elements)`
 * `void toArray(E[] array)`
 * `java.lang.String toString()`
 * `java.lang.String toString(java.lang.String indentation)`

#### `OrderedCollection<E>`
This abstract class extends the default implementations provided by the `Collection<E>` abstract class by providing additional implementations for many of the methods defined in the `Ordered<E>` interface. Again, concrete subclasses may override some of these methods with implementation specific methods that are optimized for the particular implementation. This abstract class implements the following methods:
 * `Iterator<E> createDefaultIterator()`
 * `int getNumberOfElements()`
 * `boolean containsElement(E element)`
 * `boolean addElement(E element)`
 * `boolean removeElement(E element)`
 * `void removeAllElements()`

#### `SortableCollection<E>`
This abstract class also extends the default implementations provided by the `Collection<E>` abstract class by providing additional implementations for many of the methods defined in the `Sortable<E>` interface. As above, concrete subclasses may override some of these methods with implementation specific methods that are optimized for the particular implementation. This abstract class implements the following methods:
 * `void sortElements(java.util.Comparator<? super E> comparator)`
 * `void sortElements(Sorter<E> sorter, java.util.Comparator<? super E> comparator)`

#### `Sorter<E>`
This abstract class defines a framework for each concrete sorter class that sorts the elements in a collection using a specific algorithm and comparator function. It defines the following methods which must be implemented by each concrete subclass:
 * `void sortCollection(SortableCollection<E> collection, java.util.Comparator<? super E> comparator)`

#### `Iterator<E>`
This abstract class extends the `java.util.Iterator<E>` interface and defines a framework for each concrete iterator class that allows the iteration over a collection's elements. The iterator points at the slots on either side of the elements in the collection:
```
          [element 1]   [element 2]   [element 3]  ...  [element N]
        ^             ^             ^             ^   ^             ^
     at start                                                    at end
```
This abstract class defines the following methods which must be implemented by each concrete subclass:
 * `boolean hasNextElement()`
 * `E getNextElement()`
 * `boolean hasPreviousElement()`
 * `E getPreviousElement()`
 * `void goToStart()`
 * `void goToIndex(int index)`
 * `void goToEnd()`

#### `Manipulator<E>`
This abstract class extends the framework provided by the `Iterator<E>` abstract class by providing additional method definitions which must be implemented by each concrete subclass. As with the iterator, the manipulator points at the slots on either side of the elements in the collection:
```
          [element 1]   [element 2]   [element 3]  ...  [element N]
        ^             ^             ^             ^   ^             ^
     at start                                                    at end
```
However, the manipulator defines the following additional methods which can be used to manipulate the elements in the collection:
 * `void insertElement(E element)`
 * `E removeNextElement()`
 * `E removePreviousElement()`
