## Using `SpecBuilder` to build spec:
```
spec_builder = SpecBuilder("hello", "Command containing hello world stuff!")
spec_builder.add_flag("-d", "--debug", action="store_true", required=False, default=False, help="Print extra debug information")
```
`SpecBuilder` is also compatible with adding subcommands simply by creating another `SpecBuilder` instance with your subcommmand
configuration

Adding subcommands with `SpecBuilder`:
```
subcommand_builder = SpecBuilder("foo", "fooey")
spec_builder.add_subcommand(subcommand_builder)
```
So when you run `<cmd> hello` it will execute code within `main` from `path.to.module.cli`. Your cli.py (or equivalent)
will most likely look similar to the below:
```
from clilib.util.arg_tools import arg_tools
from clilib.builders.spec import SpecBuilder
from clilib.util.logging import Logging


class TestApp:
    def __init__(self):
        spec_builder = SpecBuilder("hello", "Command containing hello world stuff!")
        # Add alias with spec builder, or manually with in dict
        spec_builder.add_alias("world")
        spec_builder.add_flag("-d", "--debug", action="store_true", required=False, default=False, help="Print extra debug information")
        spec = spec_builder.build()
        args = arg_tools.build_full_subparser(spec)
        self.args = args
        self.logger = Logging("TestApp", debug=self.args.debug).get_logger()
        self.logger.debug(args)
        self.logger.info("Hello World!")

# Run our app
# Any code can go in main(), and doesn't have to be defined in the same file
def main():
    TestApp()
```