![Java Collection Framework](https://github.com/craterdog/java-collection-framework/blob/master/docs/images/MarbleBag.jpg)

## Java Collection Framework
The Java language development team that created the original `java.util` collection classes was fairly new to object oriented design and collection frameworks and therefore made some common mistakes:
 * using implementation inheritance instead of delegation (a `Stack` is **not** a `Vector`!)
 * exposing underlying implementations (e.g. hashtable, linked list, and tree)
 * confusing _ordered_ and _sortable_ collections (e.g. `SortedSet` which is really an _ordered_ set)

We forgive them, however, since they got a lot of things right :wink:.

Subsequent additions to the `java.util` package helped address some of these issues, but the designers were somewhat constrained by the original mistakes to maintain backward compatibility.

This project starts with a clean slate. It defines a set of Java collection classes that are independent
of the `java.util` collection classes but that still interoperate with them and also integrate with the
built-in Java language features that depend on the `java.lang.Iterable` interface. These classes provide
the following nice features:

 * *simple*, easy to understand interfaces
 * *self-optimizing* implementations
 * a well designed *framework* in which to work

## Table of Contents
 * [Release Notes](#release-notes)
 * [Interfaces](#interfaces)
 * [Abstractions](#abstractions)
 * [Classes](#classes)
 * [Code Examples](#code-examples)

## Release Notes
 * [Release 3.3 (November 2014)](https://github.com/craterdog/java-collection-framework/wiki/Release-Notes#release-33-november-2014)
 * [Release 3.0 (October 2014)](https://github.com/craterdog/java-collection-framework/wiki/Release-Notes#release-30-october-2014)
 * [earlier releases...](https://github.com/craterdog/java-collection-framework/wiki/Release-Notes)

## Interfaces
The Java Collection Framework is loosely coupled via a set of interfaces that define specific aspects
of behavior for the collection classes that make up the framework. For a full screen view of this picture, click [here](https://raw.githubusercontent.com/craterdog/java-collection-framework/master/docs/images/Interfaces.png).

![Java Collection Interfaces](https://github.com/craterdog/java-collection-framework/blob/master/docs/images/Interfaces.png)

#### `Iteratable<E>`
TBD

#### `Accessible<E>`
TBD

#### `Sortable<E>`
TBD

#### `Ordered<E>`
TBD

#### `Indexed<E>`
TBD

#### `Associative<E>`
TBD

#### `LIFO<E>`
TBD

#### `FIFO<E>`
TBD

## Abstractions
The framework itself is implemented using a set of abstract classes that implement the interfaces defined above. For a full screen view of this picture, click [here](https://raw.githubusercontent.com/craterdog/java-collection-framework/master/docs/images/Abstractions.png).

![Java Collection Abstractions](https://github.com/craterdog/java-collection-framework/blob/master/docs/images/Abstractions.png)

#### `Collection<E>`
TBD

#### `OrderedCollection<E>`
TBD

#### `SortableCollection<E>`
TBD

#### `Comparator<E>`
TBD

#### `Sorter<E>`
TBD

#### `Iterator<E>`
TBD

#### `Manipulator<E>`
TBD

## Classes
And finally, the classes themselves inherit from the framework abstractions and provide the concrete functionality desired by the programmer. For a full screen view of this picture, click [here](https://raw.githubusercontent.com/craterdog/java-collection-framework/master/docs/images/Classes.png).

![Java Collection Interfaces](https://github.com/craterdog/java-collection-framework/blob/master/docs/images/Classes.png)

#### `Set<E>`
TBD

#### `Bag<E>`
TBD

#### `Map<E>`
TBD

#### `List<E>`
TBD

#### `Stack<E>`
TBD

#### `Queue<E>`
TBD

## Code Examples
TBD
