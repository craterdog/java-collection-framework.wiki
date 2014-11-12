![Java Collection Framework](https://github.com/craterdog/java-collection-framework/blob/master/docs/images/MarbleBag.jpg)

## The Java Collection Framework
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

To begin using the _Crater Dog Technologies™_ Java Collection Framework, follow the links displayed in the sidebar to the right.