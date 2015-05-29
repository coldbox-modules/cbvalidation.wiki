[&larr; Custom Message Replacements](https://github.com/ColdBox/cbox-validation/wiki/Custom-Message-Replacements)

* DiscreteValidator = operation, operationValue
* InListValidator = inList
* MaxValidator = max
* MinValidator = min
* RangeValidator = range, min, max
* RegexValidator = regex
* SameAsValidator, SameAsNoCaseValidator = sameas
* SizeValidator = size, min, max
* TypeValidator = type

```javascript
username = { required="true", requiredMessage="Please enter the {field}", size="6-8", sizeMessage="The username must be between {min} and {max} characters" }
```

