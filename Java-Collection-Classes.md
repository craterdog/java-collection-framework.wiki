The _Java Collection Classes_ inherit from the framework abstractions and provide the concrete functionality desired by the programmer. For a more detailed view of the model below, click [here](https://raw.githubusercontent.com/craterdog/java-collection-framework/master/docs/images/Classes.png).

![Java Collection Classes](https://github.com/craterdog/java-collection-framework/blob/master/docs/images/ClassesOverview.png)

#### `Bag<E>`
This concrete class implements an ordered collection that allows duplicate elements. The elements are automatically ordered using a comparator that implements the standard `java.util.Comparator<E>` interface. The default comparator uses the `java.lang.Comparable<T>.compareTo(T object)` method for the element type. This class implements the following methods:
 * `Iterator<E> createDefaultIterator()`
 * `java.util.Comparator<? super E> getComparator()`
 * `boolean isEmpty()`
 * `int getNumberOfElements()`
 * `boolean containsElement(E element)`
 * `boolean containsAllElementsIn(java.lang.Iterable<? extends E> collection)`
 * `boolean containsAnyElementsIn(java.lang.Iterable<? extends E> collection)`
 * `boolean addElement(E element)`
 * `int addElements(E[] elements)`
 * `int addElements(java.lang.Iterable<? extends E> elements)`
 * `boolean removeElement(E element)`
 * `int removeElements(E[] elements)`
 * `int removeElements(java.lang.Iterable<? extends E> elements)`
 * `void removeAllElements()`
 * `void toArray(E[] array)`
 * `String toString()`
 * `String toString(java.lang.String indentation)`

It also implements these (static) functions:
 * `<E> Bag<E> difference(Bag<E> bag1, Bag<E> bag2)`
 * `<E> Bag<E> merge(Bag<E> bag1, Bag<E> bag2)`

#### `Set<E>`
This concrete class implements an ordered collection that does **not** allow duplicate elements. The elements are automatically ordered using a comparator that implements the standard `java.util.Comparator<E>` interface. The default comparator uses the `java.lang.Comparable<T>.compareTo(T object)` method for the element type. This class implements the following methods:
 * `Iterator<E> createDefaultIterator()`
 * `java.util.Comparator<? super E> getComparator()`
 * `boolean isEmpty()`
 * `int getNumberOfElements()`
 * `boolean containsElement(E element)`
 * `boolean containsAllElementsIn(java.lang.Iterable<? extends E> collection)`
 * `boolean containsAnyElementsIn(java.lang.Iterable<? extends E> collection)`
 * `boolean addElement(E element)`
 * `int addElements(E[] elements)`
 * `int addElements(java.lang.Iterable<? extends E> elements)`
 * `boolean removeElement(E element)`
 * `int removeElements(E[] elements)`
 * `int removeElements(java.lang.Iterable<? extends E> elements)`
 * `void removeAllElements()`
 * `void toArray(E[] array)`
 * `String toString()`
 * `String toString(java.lang.String indentation)`

It also implements these (static) functions:
 * `<E> Set<E> and(Set<E> set1, Set<E> set2)`
 * `<E> Set<E> sans(Set<E> set1, Set<E> set2)`
 * `<E> Set<E> or(Set<E> set1, Set<E> set2)`
 * `<E> Set<E> xor(Set<E> set1, Set<E> set2)`

#### `List<E>`
This concrete class implements a sortable collection that uses implicit numeric (ordinal) indexes to reference its elements. The elements are maintained in the order that they are placed in the list and can be manually reordered at any time. A list may also be sorted using a sorter and comparator that implement as specific sorting algorithm. The default comparator uses the `java.lang.Comparable<T>.compareTo(T object)` method for the element type. This class implements the following methods:
 * `Iterator<E> createDefaultIterator()
 * `Manipulator<E> createDefaultManipulator()
 * `boolean isEmpty()
 * `int getNumberOfElements()
 * `boolean containsElement(E element)
 * `boolean containsAllElementsIn(java.lang.Iterable<? extends E> elements)
 * `boolean containsAnyElementsIn(java.lang.Iterable<? extends E> elements)
 * `int getIndexOfElement(E element)
 * `E getElementAtIndex(int index)
 * `Indexed<? super E> getElementsInRange(int firstIndex, int lastIndex)
 * `boolean addElement(E element)
 * `int addElements(E[] elements)
 * `int addElements(java.lang.Iterable<? extends E> elements)
 * `void insertElementBeforeIndex(E element, int index)
 * `void insertElementsBeforeIndex(java.lang.Iterable<? extends E> elements, int index)
 * `E replaceElementAtIndex(E element, int index)
 * `void sortElements(java.util.Comparator<? super E> comparator)
 * `void sortElements(Sorter<E> sorter, java.util.Comparator<? super E> comparator, )
 * `boolean removeElement(E element)
 * `E removeElementAtIndex(int index)
 * `Indexed<? super E> removeElementsInRange(int firstIndex, int lastIndex)
 * `int removeElements(E[] elements)
 * `int removeElements(java.lang.Iterable<? extends E> elements)
 * `void removeAllElements()
 * `void toArray(E[] array)
 * `String toString()
 * `String toString(String indentation)

It also implements these (static) functions:
 * `<E> List<E> concatenate(List<E> list1, List<E> list2)`

#### `Dictionary<E>`
This concrete class implements a sortable collection that uses explicit `String` keys to reference its elements. The elements are maintained in the order that they are placed in the dictionary and can be manually reordered at any time. A dictionary may also be sorted using a sorter and comparator that implement as specific sorting algorithm. The default comparator uses the `java.lang.String.compareTo(String object)` method for the element type. This class implements the following methods:
 * `Iterator<Association<String, E>> createDefaultIterator()`
 * `Manipulator<Association<String, E>> createDefaultManipulator()`
 * `boolean isEmpty()`
 * `int getNumberOfElements()`
 * `boolean containsElement(Association<String, E> element)`
 * `boolean containsAllElementsIn(java.lang.Iterable<? extends Association<String, E>> elements)`
 * `boolean containsAnyElementsIn(java.lang.Iterable<? extends Association<String, E>> elements)`
 * `E getValueForKey(String key)`
 * `Iteratable<? super String> getKeys()`
 * `Iteratable<? super E> getValues()`
 * `Iteratable<Association<String, E>> getAssociations()`
 * `void associateKeyWithValue(String key, E value)`
 * `boolean addElement(Association<String, E> element)`
 * `int addElements(Association<String, E>[] elements)`
 * `int addElements(java.lang.Iterable<? extends Association<String, E>> elements)`
 * `void sortElements(java.util.Comparator<? super Association<String, E>> comparator)`
 * `void sortElements(Sorter<Association<String, E>> sorter, java.util.Comparator<? super Association<String, E>> comparator)`
 * `E removeValueForKey(String key)`
 * `boolean removeElement(Association<String, E> element)`
 * `int removeElements(Association<String, E>[] elements)`
 * `int removeElements(java.lang.Iterable<? extends Association<String, E>> elements)`
 * `void removeAllElements()`
 * `void toArray(Association<String, E>[] array)`
 * `String toString()`
 * `String toString(String indentation)`

It also implements these (static) functions:
 * `<E> Dictionary<E> concatenate(Dictionary<E> dictionary1, Dictionary<E> dictionary2)`
 * `<E> Dictionary<E> reduce(Dictionary<E> dictionary, Set<String> keys)`

#### `Map<K, V>`
This concrete class implements a sortable collection that uses explicit arbitrary type keys to reference its elements. The elements are maintained in the order that they are placed in the map and can be manually reordered at any time. A map may also be sorted using a sorter and comparator that implement as specific sorting algorithm. The default comparator uses the `java.lang.Comparable<T>.compareTo(T object)` method for the element type. This class implements the following methods:
 * `Iterator<Association<K, V>> createDefaultIterator()`
 * `Manipulator<Association<K, V>> createDefaultManipulator()`
 * `boolean isEmpty()`
 * `int getNumberOfElements()`
 * `boolean containsElement(Association<K, V> element)`
 * `boolean containsAllElementsIn(java.lang.Iterable<? extends Association<K, V>> elements)`
 * `boolean containsAnyElementsIn(java.lang.Iterable<? extends Association<K, V>> elements)`
 * `V getValueForKey(K key)`
 * `Iteratable<? super K> getKeys()`
 * `Iteratable<? super V> getValues()`
 * `Iteratable<Association<K, V>> getAssociations()`
 * `void associateKeyWithValue(K key, V value)`
 * `boolean addElement(Association<K, V> element)`
 * `int addElements(Association<K, V>[] elements)`
 * `int addElements(java.lang.Iterable<? extends Association<K, V>> elements)`
 * `void sortElements(java.util.Comparator<? super Association<K, V>> comparator)`
 * `void sortElements(Sorter<Association<K, V>> sorter, java.util.Comparator<? super Association<K, V>> comparator)`
 * `V removeValueForKey(K key)`
 * `boolean removeElement(Association<K, V> element)`
 * `int removeElements(Association<K, V>[] elements)`
 * `int removeElements(java.lang.Iterable<? extends Association<K, V>> elements)`
 * `void removeAllElements()`
 * `void toArray(Association<K, V>[] array)`
 * `String toString()`
 * `String toString(String indentation)`

It also implements these (static) functions:
 * `<K, V> Map<K, V> concatenate(Map<K, V> map1, Map<K, V> map2)`
 * `<K, V> Map<K, V> reduce(Map<K, V> map, Set<K> keys)`

#### `Queue<E>`
This concrete class implements a closed collection that restricts access to its elements to a _first in first out_ (FIFO) order. It is _thread safe_ so that multiple threads can be putting elements on the queue while other threads are removing elements from the queue. This class implements the following methods:
 * `Iterator<E> createDefaultIterator()`
 * `boolean isEmpty()`
 * `int getNumberOfElements()`
 * `void addElementToTail(E element)`
 * `E getHeadElement()`
 * `E removeElementFromHead()`
 * `void removeAllElements()`
 * `void toArray(E[] array)`
 * `String toString()`
 * `String toString(String indentation)`

#### `Stack<E>`
This concrete class implements a closed collection that restricts access to its elements to a _last in first out_ (LIFO) order. This class implements the following methods:
 * `Iterator<E> createDefaultIterator()`
 * `boolean isEmpty()`
 * `int getNumberOfElements()`
 * `void pushElementOnTop(E element)`
 * `E getTopElement()`
 * `E popElementOffTop()`
 * `void removeAllElements()`
 * `void toArray(E[] array)`
 * `String toString()`
 * `String toString(String indentation)`
