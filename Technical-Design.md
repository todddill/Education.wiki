## Application Organization
* Organize application code by feature rather than by technical functionality.  Makes things easier to find.  So don't put things into folders like "model", or "controller", or "data" or the like.  Rather, create folders like "createOrder", "viewInventory", etc.

## Dependency Injection
Use constructor injection to guarantee that a class cannot be created without its dependency.  Use property (or setter) injection otherwise.

## SOLID Principles
* Single Responsibility - "There should never be more than one reason for a class to change."  
* Open/Closed
* Liskov Substitution
* Interface Segregation
* Dependency Inversion