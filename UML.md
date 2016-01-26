## Use case diagrams
* **_Extend_** is a relationship used when a use case _conditionally_ adds steps to another.
* **_Include_** is a relationship used for use case fragments that are repeated in multiple use cases. These fragments cannot stand alone and the original use case is incomplete without them.

![Use case example](http://agilemodeling.com/images/models/useCaseReuse.gif)

## Class Diagrams
Relationships are the connections between classes.
*  Associations – a structural connection between classes or objects
*  Whole/part – when one class represents the whole object and other classes represent parts.

![](https://geertbellekens.files.wordpress.com/2010/12/association-aggregation-composition-notation.png)

### Associations
*  The simplest type of relationship
*  Association classes are those that are used to break up a many-to-many association between classes.
*  An object in a class may have a relationship to other objects in the same class, called a reflexive association.

### Whole/Part Relationships
*  When one class represents the whole object, and other classes represent parts the whole acts as a container for the parts.
*  Categories - Aggregation, Collection, Composition

_**Aggregation**_
* A “has a” relationship.  A car "has a" tire.
* Provides a means of showing that the whole object is composed of the sum of its parts

_**Collection**_
* Consists of a whole and its members
* Members may change, but the whole retains its identity
* A weak association
* Passengers on a bus for example

![](http://metaforclimate.eu/trac/raw-attachment/wiki/tickets/185/uml_collection.gif)

_**Composition**_
* The whole has a responsibility for the parts, and is a stronger relationship.
* If the whole is deleted, all parts are deleted.
* Like a birthday cake - if you discard the cake, you discard the icing, the cake, and the decorations.

## References
* [What's is the difference between include and extend in use case diagram?](http://stackoverflow.com/questions/1696927/whats-is-the-difference-between-include-and-extend-in-use-case-diagram)
* [UML class diagram notations: Differences between Association, Aggregation and Composition](http://programmers.stackexchange.com/questions/235313/uml-class-diagram-notations-differences-between-association-aggregation-and-co)
* [UML Videos from Clint Edmondson](http://channel9.msdn.com/Niners/clinted) - this is a great series of videos that explains each the UML diagrams and its relationship to the other diagrams.  It's centered on creating diagrams in Microsoft Visual Studio, but the concepts apply no matter what tool you use to create the diagrams.
* [UML Composition vs Aggregation vs Association](http://bellekens.com/2010/12/20/uml-composition-vs-aggregation-vs-association/)






