In clilib 3.0, if you're not using EasyCLI, you can also manually set up your specification in the same way you have in previous versions of clilib, though the specification is a bit different.
```
{
  "name": string,
  "desc": string,
  "flags": [ { "names": [ string, string ], **argparse_args }, ... ],
  "positionals": [ { "name": string, **argparse_args }, ... ],
  "subcommands": [ <This Specification>, ],
}
```
The main difference between versions is that **all dictionary values other than 'name(s)' are passed directly to argparse**, which means if argparse updates, clilib will not necessarily need to. This also allows for greater flexibility when it comes to setting up positionals and flags.

You can also use [SpecBuilder](https://github.com/gageleblanc/clilib/wiki/SpecBuilder) to build argument specifications, if you prefer. 

This specification can be passed to the same methods from previous versions, and additionally two more:

* build_full_parser - Builds a full parser object, useful for manually configuring argparse.
* build_full_subparser - Builds full subparser from specification. Useful for simple, in module-based clilib subcommands
* build_nested_subparsers - Builds nested subparsers from specification. Useful for complex, modules-based clilib subcommands
* build_full_cli - Builds full CLI argument specification and parses arguments
* build_simple_parser - Builds a simple parser intended for use in single file scripts. Subcommands in this specification will not be implemented. 

### Examples:

You can also manually build your parser if you need more flexibility. Instead of using `build_full_subparser`,
you can use `build_full_parser`, which will return a `parser, subparser` tuple. You can use these to manually
add arguments as shown below:

```
from clilib.util.util import Util
from clilib.util.arg_tools import arg_tools


def main():
    self.command_methods = {
        'off': self.light_off,
        'on': self.light_on
    }
    self.spec = {
        "desc": 'Switch lights on and off. Supported subcommands are: {}'.format(", ".join(self.command_methods.keys())),
        "name": 'switch'
    }
    parser, subparser = arg_tools.build_full_parser(self.spec)
    subparser.add_argument('subcommand', metavar='SUBCOMMAND', help='Subcommand for switch command.', default=False)
    subparser.add_argument('id', metavar='ID', help='ID of the light or group to manipulate', type=int,
                           default=False)
    subparser.add_argument('-d', '--debug', help="Add extended output.", required=False, default=False,
                               action='store_true')
    subparser.add_argument('-g', '--group', help="Switch group instead of light.", required=False, default=False,
                           action='store_true')
    args = parser.parse_args()
    self.args = args
    self.args.logger = Util.configure_logging(args, __name__)
    self.command_methods[args.subcommand]()
```
