## Model, View, Controller (MVC) Pattern
**Controller** - focus on setting up the model.  Keep complexity out of the controller.  Insulate it from the outside world to improve testability.

**Model** - Should contain and retrieve the data that it needs.  Should contain methods that respond to events (user) that might require the model to change.

## Overloading
Two methods with the same name, but different signatures.  Overloading is resolved at compile time.  Defines polymorphism.

## Overriding
Redefine a method from a parent class.  Exact same signature.  Overriding is resolved at run time.