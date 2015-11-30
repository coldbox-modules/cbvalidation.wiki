[&larr; Valid Constraints](https://github.com/ColdBox/cbox-validation/wiki/Valid-Constraints)

## Usage

The `unique` constraint is part of the [cborm](https://github.com/coldbox/cbox-cborm) module.  So make sure that it is installed first.

```bash
box install cborm
```

## Case Sensitivity
If you will be using the unique constraint, then the name of the property has to be **EXACTLY** the same case as the constraint name. To do this, use single or double quotes to declare the constraint name. Please see example below. 
 
```javascript
this.constraints = {
  "username" = { required=true, unique=true },
  "email" = { required=true, unique=true }
};
```