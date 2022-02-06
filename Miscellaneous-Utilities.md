Clilib contains some various utilities to speed up development or prevent repeatedly writing the same things. Anything not covered elsewhere in the wiki should be covered here briefly at the very least.

### dict_path
While dict_path is still useful in some circumstances, SearchableDict is more versatile at this point. 

Traverses given dictionary and returns result based on given path

* d: Dictionary to traverse
* path: Path used to return result 

#### Example:
```
from clilib.util.dict import dict_path
d = {"foo": {"bar": ["baz", "foobar", {"hello": "world"}]}}
print(dict_path(d, "foo.bar[2].hello")) # world
```

### SchemaValidator
Uses given schema which is dictionary of "key" mapped to value type to validate dictionaries
Can validate multi-nested dictionaries with multi-nested schemas

* schema: Dictionary containing key -> type maps
* strict: Fail if schema key is not in dictionary to be validated

#### Methods:

* `validate(d: dict)` - Validates given dictionary against schema, raises errors if configuration is invalid.

#### Examples:

Non-strict validator:
```
schema = {"console_log": bool, "log_to_file": bool, "log_dir": str}
config = {"console_log": True, "log_to_file": False}
validator = SchemaValidator(schema) # Non-strict validator
validator.validate(config) # OK
config["console_log"] = "False"
validator.validate(config) # TypeError
```

Strict validator:
```
schema = {"console_log": bool, "log_to_file": bool, "log_dir": str}
config = {"console_log": True, "log_to_file": False}
validator = SchemaValidator(schema, True) # Strict validator
validator.validate(config) # IndexError
```