This page provides simple coding examples for each of the collection classes:
 * [Bags](#bags)
 * [Sets](#sets)
 * [Lists](#lists)
 * [Dictionaries](#dictionaries)
 * [Maps](#maps)
 * [Queues](#queues)
 * [Stacks](#stacks)

The generated output for each example is also shown.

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

#### Maps
Here is some simple example code using the `Map` class:
```java
    // Create an empty map
    Map<URL, Double> stocks = new Map<>();
    logger.info("Start with an empty map of stock prices: {}", stocks);

    // Add some closing stock prices to it
    URL apple = new URL("http://apple.com");
    stocks.associateKeyWithValue(apple, 112.40);
    URL google = new URL("http://google.com");
    stocks.associateKeyWithValue(google, 526.98);
    URL amazon = new URL("http://amazon.com");
    stocks.associateKeyWithValue(amazon, 306.64);
    logger.info("Add some closing stock prices: {}", stocks);

    // Retrieve the closing price for Google
    double price = stocks.getValueForKey(google);
    logger.info("Google's closing stock price is {}", price);

    // Sort the stock prices by company URL
    stocks.sortElements();
    logger.info("The stock prices sorted by company web site: {}", stocks);
```

It generates the following output:
```
[main] INFO Start with an empty map of stock prices: []
[main] INFO Add some closing stock prices: [
    http://apple.com: 112.4,
    http://google.com: 526.98,
    http://amazon.com: 306.64
]
[main] INFO Google's closing stock price is 526.98
[main] INFO The stock prices sorted by company web site: [
    http://amazon.com: 306.64,
    http://apple.com: 112.4,
    http://google.com: 526.98
]
```

#### Queues
Here is some simple example code that uses the `Queue` class. First, we define a `Producer` class that puts things on the queue:
```java
private class Producer implements Runnable {
    private final Queue<Integer> queue;

    private Producer(Queue<Integer> queue) {
        this.queue = queue;
    }

    @Override
    public void run() {
        logger.info("  The producer thread has started...");
        try {
            for (int i = 0; i < 100; i++) {
                queue.addElementToTail(i);
            }
        } catch (InterruptedException ex) {
            logger.info("  The producer thread was interrupted.");
        }
        logger.info("  The producer thread has completed.");
    }
}
```

Next, we define a `Consumer` class that pulls things off the queue:
```java
private class Consumer implements Runnable {
    private final Queue<Integer> queue;

    private Consumer(Queue<Integer> queue) {
        this.queue = queue;
    }

    @Override
    public void run() {
        logger.info("  A consumer thread has started...");
        try {
            for (int i = 0; i < 50; i++) {
                queue.removeElementFromHead();
            }
        } catch (InterruptedException ex) {
            logger.info("  A consumer thread was interrupted.");
        }
        logger.info("  A consumer thread has completed.");
    }
}
```

And finally, we define code that uses these classes:
```java
    // Allocate an empty queue
    Queue<Integer> queue = new Queue<>(256);  // capacity of 256 elements

    // Start up some consumers
    Consumer consumer1 = new Consumer(queue);
    new Thread(consumer1).start();
    Consumer consumer2 = new Consumer(queue);
    new Thread(consumer2).start();

    // Start up a producer
    Producer producer = new Producer(queue);
    new Thread(producer).start();

    // Wait for them to process the messages
    Thread.sleep(200);
```

It generates the following output:
```
[Thread-0] INFO A consumer thread has started...
[Thread-1] INFO A consumer thread has started...
[Thread-2] INFO The producer thread has started...
[Thread-2] INFO The producer thread has completed.
[Thread-0] INFO A consumer thread has completed.
[Thread-1] INFO A consumer thread has completed.
```

#### Stacks
Here is some simple example code using the `Stack` class:
```java
    // Allocate an empty stack
    Stack<String> stack = new Stack<>();
    logger.info("Start with an empty stack: {}", stack);

    // Push a rock onto it
    String rock = "rock";
    stack.pushElementOnTop(rock);
    assert stack.getTopElement().equals(rock);
    logger.info("Push a rock on it: {}", stack);

    // Push paper onto it
    String paper = "paper";
    stack.pushElementOnTop(paper);
    assert stack.getTopElement().equals(paper);
    logger.info("Push paper on it: {}", stack);

    // Push scissors onto it
    String scissors = "scissors";
    stack.pushElementOnTop(scissors);
    assert stack.getTopElement().equals(scissors);
    assert stack.getNumberOfElements() == 3;
    logger.info("Push scissors on it: {}", stack);

    // Pop off the scissors
    assert stack.popElementOffTop().equals(scissors);
    assert stack.getNumberOfElements() == 2;
    logger.info("Pop scissors from it: {}", stack);

    // Pop off the paper
    assert stack.popElementOffTop().equals(paper);
    assert stack.getNumberOfElements() == 1;
    logger.info("Pop paper from it: {}", stack);

    // Pop off the rock
    assert stack.popElementOffTop().equals(rock);
    assert stack.isEmpty();
    logger.info("Pop rock from it: {}", stack);
```

It generates the following output:
```
[main] INFO Start with an empty stack: []
[main] INFO Push a rock on it: [
    rock
]
[main] INFO Push paper on it: [
    rock,
    paper
]
[main] INFO Push scissors on it: [
    rock,
    paper,
    scissors
]
[main] INFO Pop scissors from it: [
    rock,
    paper
]
[main] INFO Pop paper from it: [
    rock
]
[main] INFO Pop rock from it: []
```
