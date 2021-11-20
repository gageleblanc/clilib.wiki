EasyCLI allows you to turn any function or class (with a docstring) into a CLI application, using arguments, annotations, defaults (and if applicable, methods) from your object, without any extra code necessary!

## Examples
Given the example class below:
```
from clilib.builders.app import EasyCLI


class TestCommand:
    """
    A test command class
    :param debug: Add additional debugging output.
    """
    def __init__(self, debug: bool = False):
        self.debug = debug
        self.logger = Logging("TestCommand", debug=debug).get_logger()

    def hello(self, target: str):
        """
        Say hello
        :param target: Target for message
        :return:
        """
        self.logger.info("Hello %s" % target)

    def goodbye(self, target: str = "World"):
        """
        Say goodbye
        :param target: Target for message
        :return:
        """
        self.logger.info("Goodbye %s" % target)

    def _this_shouldnt_register(self):
        self.logger.info("oh no!")
```
You could simply decorate this class with `@EasyCLI`, or you could call `EasyCLI(TestCommand)`, and whenever this script is run, it will be inspected and turned into a CLI application. 

EasyCLI also accepts one other argument, `execute`, which is a boolean with a default of True. If set to false, EasyCLI will skip automatic execution of your application, and you will have to manually execute it with `EasyCLI.execute_cli()`

Executing the above:
```
# This will automatically execute the generated application when this file is 
# loaded. Useful for single-file applications
@EasyCLI
TestCommand:
    ...
```

```
# This will automatically execute the generated application when this file is 
# loaded. Useful for single-file applications
easy_cli = EasyCLI(TestCommand)
```

```
# This will execute the generated application based on a condition set previously. 
# This is useful in a more versatile environment.
easy_cli = EasyCLI(TestCommand, execute=False)
if condition:
    easy_cli.execute_cli()
``` 
### Aliases
Aliases are supported for class-based applications via an extra, custom line in the docstring. We could add an alias to the above application like this:
```
    def goodbye(self, target: str = "World"):
        """
        Say goodbye
        :alias gb: 
        :param target: Target for message
        :return:
        """
        self.logger.info("Goodbye %s" % target)
```
In the above, we add an `:alias` line to the docstring, with the alias being one space after the identifier, and followed immediately by a colon `:`. This will allow us to call our subcommand like this: `<command> gb` instead of `<command> goodbye`

## Documentation
### `EasyCLI(obj : Union[FunctionType, Class], execute: bool = False)`
Given `obj`, EasyCLI will automatically inspect and gather arguments, defaults, sub-classes (if applicable) and annotations, parse them, and add them to a specification. If `execute` is true, EasyCLI will resolve the proper path to the target command and execute it with the given arguments, or print help and exit given incorrect arguments. 
#### Methods:
##### `execute_cli(self) -> None`
This will execute the generated command-line application after EasyCLI has been initialized with a valid object, assuming `execute` was originally set to false. Running this many times may result in unexpected behavior.