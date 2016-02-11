To understand how types are added to the serialiser let's take a look at the code used in ForerunnerDB to register a handler for the native JavaScript Date() object instance.

```js
this.registerHandler('$date', function (objInstance) {
	if (objInstance instanceof Date) {
		// Augment this date object with a new toJSON method
		objInstance.toJSON = function () {
			return "$date:" + this.toISOString();
		};

		// Tell the converter we have matched this object
		return true;
	}

	// Tell converter to keep looking, we didn't match this object
	return false;
}, function (data) {
	if (typeof data === 'string' && data.indexOf('$date:') === 0) {
		return self.convert(new Date(data.substr(6)));
	}

	return undefined;
});
```