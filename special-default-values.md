Sometimes we need a specific default values that cannot be setup in attribute (ex: DateTime.MaxValue).

There are the following predefined values:

For `DateTime` properties:
* DefaultValue = "minvalue" then the value = `DateTime.MinValue`.
* DefaultValue = "maxvalue" then the value = `DateTime.MaxValue`.
* DefaultValue = date time as string(ex: `1983.10.03`) then the value = parsed date time.

For `Guid` properties:
* DefaultValue = "empty" then the value = `Guid.Empty`.
* DefaultValue = guid as string(ex: `e0f5747e-956f-4b23-9c54-dd5a6b2cd05f`) then the value = parsed guid.
