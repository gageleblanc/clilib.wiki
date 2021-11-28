Clilib provides two supported methods (post 3.0) to load and manage configuration files. Both take the same arguments and allow you to do the same things with the resulting object.

### JSONConfigurationFile
Load JSON configuration file from disk, use auto_create if not None and file does not exist.

`__init__(self, config_path: str, schema: dict = None, schema_strict: bool = False, auto_create: dict = None, write_on_set: bool = False)`

**Required Arguments:**

* config_path: Path to configuration file

**Optional Arguments**

* schema: Validation schema for validating loaded config. This is optional
* schema_strict: Schema validation is strict, failing if keys are missing from loaded config
* auto_create: Dictionary of defaults for auto creation, or None
* write_on_set: Boolean value which tells object whether to write to disk when a value in the config is changed.

### YAMLConfigurationFile
Load YAML configuration file from disk, use auto_create if not None and file does not exist.

`__init__(self, config_path: str, schema: dict = None, schema_strict: bool = False, auto_create: dict = None, write_on_set: bool = False)`

**Required Arguments:**

* config_path: Path to configuration file

**Optional Arguments**

* schema: Validation schema for validating loaded config. This is optional
* schema_strict: Schema validation is strict, failing if keys are missing from loaded config
* auto_create: Dictionary of defaults for auto creation, or None
* write_on_set: Boolean value which tells object whether to write to disk when a value in the config is changed.

### Examples:

```
config = JSONConfigurationFile('/etc/clilib/app_name/logging.json')
print(config["console_log"])  # False
print(config(".console_log")) # False
config["console_log"] = True
print(config["console_log"])  # True
```

You can manually write the configuration file with the `write` method.

**Note:** YAMLConfigurationFile will write the configuration file with a no-alias dumper by default, which is not currently configurable.