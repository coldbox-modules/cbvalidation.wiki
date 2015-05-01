In your ColdBox.cfc [Configuration File](http://wiki.coldbox.org/wiki/ConfigurationCFC.cfm) you can declare the following validation structure to configure the validation engine:
| This | Row |
|---|---|
| Hola | hola |
```js
validation = {
	manager = "class path",
  	sharedConstraints = {
    	sharedName = { constraints }
  	}
}
```




