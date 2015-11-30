If you are using i18n (Internationalization and Localization) in your ColdBox applications you can also localize your validation error messages from the ColdBox validators.

> **Info** You do not need to install the `cbi18n` module.  This module is already a dependency of the `cbvalidation` module.

You will do this by our lovely conventions for you resource bundle keys:

Objects:

```javascript
{ObjectName}.{Field}.{ConstraintType}}=Message
```

Forms with Shared Constraints Name
```javascript
{SharedConstraintName}.{Field}.{ConstraintType}=Message
```

Forms with No Shared Constraints

```javascript
GenericForm.{Field}.{ConstraintType}=Message
```

We also setup lots of global `{Key}` replacements for your messages and also several that the core constraint validators offer as well:

* [Global {} replacements](https://github.com/ColdBox/cbox-validation/wiki/i18n-Global-Replacements)
* [Validator {}  replacements](https://github.com/ColdBox/cbox-validation/wiki/i18n-Validator-Replacements)