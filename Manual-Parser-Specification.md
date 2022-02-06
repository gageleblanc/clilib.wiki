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