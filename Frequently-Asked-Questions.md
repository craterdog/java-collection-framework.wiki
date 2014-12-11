#### Why is this project called a collection _framework_?
The main goal of the project is to provide a simple to use set of the typical collection classes that needed by most programming projects. But a secondary goal is to do this in a way that makes it easy to define your own special purpose collection classes as well.  The abstract classes (abstractions) provided in this project define a framework within which to define both the typical collection classes which come with the framework but also any additional collection classes that the user might want to define themselves. This project even takes it one step further by having the abstractions implement a set of interfaces also provided by the project.  The interfaces define the different views a collection might want to expose and can be used to define additional collection frameworks or extend the existing framework.

#### Why aren't the standard Java collections good enough?
This is obviously a great question to ask since so many projects already use the standard Java collections without too many issues and they are therefore very well tested. Nevertheless, they do suffer from "old age".  They were developed nearly two decades ago at a time when people weren't as familiar with good (and more importantly pragmatic) object oriented techniques and were initially done void of any coherent framework. This makes them hard to understand and a bit tedious to use. There are also newer, better performing algorithms available now that weren't available when the original classes were first implemented tying them to older approaches for backward compatibility.

#### Why do the collection indexes start with one instead of zero?
There is a long standing tradition of using zero-based indexing when accessing arrays and collections. This dates back to the days of **C** where the indexes were referring directly to offsets in memory. The need for this convention has long passed, and it is now time to follow a more intuitive indexing strategy that makes sense to humans and fits in better with the additional reversed indexing style supported by many of the newer scripting languages. Humans number things using ordinal numbers "first", "second", "third", or 1, 2, 3. This project uses the same approach for the indexes in its collections.

#### How do the collections "self optimize"?
The primitive collections that underlie the `List`, `Dictionary`, `Map`, `Queue`, and `Stack` collections manage the size of the arrays that are used to store their elements. When an array gets full, its size is doubled. When an array gets to 1/4 full, its size is halved. This approach ensures that memory is reclaimed as the size of the collections shrink. The implementations also originally optimized the underlying structure between an _array_ and a _linked list_ based on the ratio of reads to writes but performance analysis found that the array is significantly better in very nearly all cases, so now a _linked list_ is only used to order the associations in the `Map` and `Dictionary` classes, with a _hash table_ being used to index them.
 
#### I know what interfaces and classes are, but what are _abstractions_?

#### Why are the method names so long?

#### Why are all sets (and bags) ordered?

#### What is the deference between an _ordered_ set and a _sortable_ set?

#### What is the difference between a dictionary and a map?

#### What do the acronyms FIFO and LIFO mean?

#### Why isn't there a linked list among the collection classes?

#### Why is a randomized binary tree better than other tree implementations like red-black, splay, or treap?
