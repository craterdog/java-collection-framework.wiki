#### Bags
Here is some simple example code using the `Bag` class:
```java
    // Create an empty bag
    Bag<Integer> emptyBag = new Bag<>();

    // Create a bag with items in it
    Integer[] first = { 1, 5, 3 };
    Bag<Integer> firstBag = new Bag<>(first);

    // Create a second bag with items in it
    Integer[] second = { 4, 2, 6, 4 };
    Bag<Integer> secondBag = new Bag<>(second);

    // Create a third bag with all the items in it
    Integer[] third = { 1, 2, 3, 4, 4, 5, 6 };
    Bag<Integer> thirdBag = new Bag<>(third);

    // Merge a bag with the empty bag
    Bag<Integer> bag = Bag.merge(emptyBag, firstBag);
    assert bag.equals(firstBag);
    logger.info("{} merged with {} yields {}", emptyBag, firstBag, bag);

    // Merge two bags with items in them
    bag = Bag.merge(firstBag, secondBag);
    assert bag.equals(thirdBag);
    logger.info("{} merged with {} yields {}", firstBag, secondBag, bag);

    // Find the difference between an empty bag and one with items in it
    bag = Bag.difference(emptyBag, firstBag);
    assert bag.isEmpty();
    logger.info("The difference between {} and {} is {}", emptyBag, firstBag, bag);

    // Find the difference between a bag with items in it and an empty bag
    bag = Bag.difference(firstBag, emptyBag);
    assert bag.equals(firstBag);
    logger.info("The difference between {} and {} is {}", firstBag, emptyBag, bag);

    // Find the difference between two bags with items in them
    bag = Bag.difference(thirdBag, firstBag);
    assert bag.equals(secondBag);
    logger.info("The difference between {} and {} is {}", thirdBag, firstBag, bag);
```

It generates the following output:
```
[main] INFO [] merged with [1, 3, 5] yields [1, 3, 5]
[main] INFO [1, 3, 5] merged with [2, 4, 4, 6] yields [1, 2, 3, 4, 4, 5, 6]
[main] INFO The difference between [] and [1, 3, 5] is []
[main] INFO The difference between [1, 3, 5] and [] is [1, 3, 5]
[main] INFO The difference between [1, 2, 3, 4, 4, 5, 6] and [1, 3, 5] is [2, 4, 4, 6]
```

#### Sets
Here is some simple example code using the `Set` class:
```java
    // Create some sets
    Set<Integer> emptySet = new Set<>();

    Integer[] first = { 1, 2, 3, 4 };
    Set<Integer> firstSet = new Set<>(first);

    Integer[] second = { 3, 4, 5, 6 };
    Set<Integer> secondSet = new Set<>(second);

    Integer[] third = { 3, 4 };
    Set<Integer> thirdSet = new Set<>(third);

    Integer[] fourth = { 1, 2 };
    Set<Integer> fourthSet = new Set<>(fourth);

    Integer[] fifth = { 1, 2, 3, 4, 5, 6 };
    Set<Integer> fifthSet = new Set<>(fifth);

    Integer[] sixth = { 1, 2, 5, 6 };
    Set<Integer> sixthSet = new Set<>(sixth);

    // Find the logical "and" with an empty set
    Set<Integer> set = Set.and(emptySet, firstSet);
    assert set.isEmpty();
    logger.info("{} and {} yields {}", emptySet, firstSet, set);

    // Find the logical "and" with non-empty sets
    set = Set.and(firstSet, secondSet);
    assert set.equals(thirdSet);
    logger.info("{} and {} yields {}", firstSet, secondSet, set);

    // Find the logical "sans" (same as "a and not b")
    set = Set.sans(firstSet, secondSet);
    assert set.equals(fourthSet);
    logger.info("{} sans {} yields {}", firstSet, secondSet, set);

    // Find the logical "or" with an empty set
    set = Set.or(emptySet, firstSet);
    assert !set.isEmpty();
    logger.info("{} or {} yields {}", emptySet, firstSet, set);

    // Find the logical "or" with non-empty sets
    set = Set.or(firstSet, secondSet);
    assert set.equals(fifthSet);
    logger.info("{} or {} yields {}", firstSet, secondSet, set);

    // Find the logical "xor" (same as "(a and not b) or (not a and b)")
    set = Set.xor(firstSet, secondSet);
    assert set.equals(sixthSet);
    logger.info("{} xor {} yields {}", firstSet, secondSet, set);
```

It generates the following output:
```
[main] INFO [] and [1, 2, 3, 4] yields []
[main] INFO [1, 2, 3, 4] and [3, 4, 5, 6] yields [3, 4]
[main] INFO [1, 2, 3, 4] sans [3, 4, 5, 6] yields [1, 2]
[main] INFO [] or [1, 2, 3, 4] yields [1, 2, 3, 4]
[main] INFO [1, 2, 3, 4] or [3, 4, 5, 6] yields [1, 2, 3, 4, 5, 6]
[main] INFO [1, 2, 3, 4] xor [3, 4, 5, 6] yields [1, 2, 5, 6]
```

#### Lists
Here is some simple example code using the `List` class:
```java
    // Create a list with items in it
    Integer[] fib = { 1, 1, 2, 3, 5, 8, 13, 21 };
    List<Integer> list = new List<>(fib);
    logger.info("A list of the fibonacci numbers: {}", list);

    // Retrieve an element from the list
    int index = 6;
    int element = list.getElementAtIndex(index);
    assert element == 8;
    logger.info("The sixth element in {} is {}", list, element);

    // Retrieve a range of elements from the list
    List<Integer> sublist = list.getElementsInRange(2, 4);
    logger.info("The elements from {} in the index range [2..4] are {}", list, sublist);

    // Lookup the index of the first matching element in the list
    element = 1;
    index = list.getIndexOfElement(element);  // finds the first instance of the element
    assert index == 1;
    logger.info("The index of the first element in {} with value 1 is {}", list, index);

    // Append an element to the list
    element = list.getElementAtIndex(-1) + list.getElementAtIndex(-2);  // add the last two
    list.addElement(element);
    logger.info("Appended a new fibonacci number to the list: {}", list);

    // Replace the last element in the list
    element = 144;
    index = -1;  // last element
    list.replaceElementAtIndex(element, index);
    logger.info("Replaced the last element with 144: {}", list);

    // Insert an element at the beginning of the list
    element = 0;
    index = 1;
    list.insertElementBeforeIndex(element, index);
    assert list.getElementAtIndex(index) == element;
    logger.info("Inserted zero as the first element in the list: {}", list);

    // Insert new elements before the tenth element in the list
    index = 10;
    Integer[] moreFibs = { 34, 55, 89 };
    sublist = new List<>(moreFibs);
    list.insertElementsBeforeIndex(sublist, index);
    assert list.getElementAtIndex(index).equals(sublist.getElementAtIndex(1));
    logger.info("Inserted {} before the tenth element: {}", sublist, list);

    // Remove the first element from the list
    index = 1;
    element = 0;
    assert element == list.removeElementAtIndex(index);
    logger.info("Removed the first element from the list: {}", list);

    // Remove the last four elements from the list
    sublist.addElement(144);
    List<Integer> removedElements = list.removeElementsInRange(-1, -4);
    assert sublist.equals(removedElements);
    logger.info("Removed {} from the list: {}", removedElements, list);
```

It generates the following output:
```
[main] INFO A list of the fibonacci numbers: [1, 1, 2, 3, 5, 8, 13, 21]
[main] INFO The sixth element in [1, 1, 2, 3, 5, 8, 13, 21] is 8
[main] INFO The elements from [1, 1, 2, 3, 5, 8, 13, 21] in the index range [2..4] are [1, 2, 3]
[main] INFO The index of the first element in [1, 1, 2, 3, 5, 8, 13, 21] with value 1 is 1
[main] INFO Appended a new fibonacci number to the list: [1, 1, 2, 3, 5, 8, 13, 21, 34]
[main] INFO Replaced the last element with 144: [1, 1, 2, 3, 5, 8, 13, 21, 144]
[main] INFO Inserted zero as the first element in the list: [0, 1, 1, 2, 3, 5, 8, 13, 21, 144]
[main] INFO Inserted [34, 55, 89] before the tenth element: [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144]
[main] INFO Removed the first element from the list: [1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144]
[main] INFO Removed [34, 55, 89, 144] from the list: [1, 1, 2, 3, 5, 8, 13, 21]
```

#### Dictionaries
Here is some simple example code using the `Dictionary` class:
```java
    // Create a dictionary with some associations in it
    String[] keys = { "charlie", "bravo", "delta" };
    Integer[] values = { 3, 2, 4 };
    Dictionary<Integer> dictionary = new Dictionary<>(keys, values);
    logger.info("A dictionary of numbers: {}", dictionary);

    // Add a new association
    dictionary.associateKeyWithValue("alpha", 1);
    logger.info("Appended a \"alpha-1\" key-value pair: {}", dictionary);

    // Sort the dictionary
    dictionary.sortElements();
    logger.info("The list now sorted: {}", dictionary);

    // Retrieve the value for a key
    int value = dictionary.getValueForKey("charlie");
    logger.info("The value for key \"charlie\" is: {}", value);

    // Remove an association
    dictionary.removeValueForKey("charlie");
    logger.info("With the value for key \"charlie\" removed: {}", dictionary);
```

It generates the following output:
```
[main] INFO A dictionary of numbers: [
    charlie: 3,
    bravo: 2,
    delta: 4
]
[main] INFO Appended a "alpha-1" key-value pair: [
    charlie: 3,
    bravo: 2,
    delta: 4,
    alpha: 1
]
[main] INFO The list now sorted: [
    alpha: 1,
    bravo: 2,
    charlie: 3,
    delta: 4
]
[main] INFO The value for key "charlie" is: 3
[main] INFO With the value for key "charlie" removed: [
    alpha: 1,
    bravo: 2,
    delta: 4
]
```