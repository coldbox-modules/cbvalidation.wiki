[&larr; Validating Constraints](https://github.com/ColdBox/cbox-validation/wiki/Validating-Constraints)

We also have the ability to validate a target object with custom a-la-carte constraints by passing the constraints inline:

```javascript
myConstraints = {
		login = { required=true, size=6..10}, password = { required=true, size=6..10}
	};
	prc.results = validateModel(target=user,constraints=myConstraints);
```

This will validate the object using the inline constraints that you built.



