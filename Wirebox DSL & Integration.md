ColdBox will create two binder mappings for you on application startup:
* WireBoxValidationManager : A reference to the application's validation manager
* WireBoxValidationManagerPath : A reference to the path or id the application was configured with


We also expanded the [WireBox](http://wiki.coldbox.org/wiki/WireBox.cfm) injection DSL with coldbox:validationManager to get a reference to the application's validation manager in any dependency injection enabled object.

```javascript
// get reference
property name="validationManager" inject="coldbox:validationManager";
property name="validationManager" inject="id:WireBoxValidationManager";
// or map it
map("ValidationManager").toDSL("coldbox:validationManager");
```

You can also retrieve the path or id of the validation manager and retrieve it like so, or you could even map it yourself.

```javascript
// Get validation manager
var validationManager = wirebox.getInstance( "WireBoxValidationManager" );
```

