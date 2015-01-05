**Directives** - fit between the Model and the View.  Keeps them separate but allows them to communicate indirectly and pass data back and forth.  They are the glue between the Model and the View.  Hooks into the HTML.

**Services** - containers for logic that does not fit in the Model, View or Directives.  Perpetuates re-use. Controllers and Directives use services, Views do not.  Easy to unit test.  Help extract complexity from the controller.  This complexity can then be injected into the controller as required, but is not a dependency.  Services can be used to:
* facilitate reuse
* store data - the same instance of a service can be passed to different controllers
* manage complexity

Use a factory to register services with Angular.

### Anonymous functions vs. named functions
Named functions tend to be easier to read.  Anonymous functions basically define all the parameters, the injection, and the function inline, with the function as the last parameter.  Named functions separate these out and make them easier to read.

[Minimal Angular module/syntax approach using an IIFE](http://toddmotto.com/minimal-angular-module-syntax-approach-using-an-iife/)


