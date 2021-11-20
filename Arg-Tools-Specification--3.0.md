The `arg_tools` class contains various methods that can automatically set up argument parsing for your command line application. In order for these methods to automatically set up argparse, you'll need to pass a specifically formatted specification to it, an example is below:

```
{
	"desc": 'Switch lights on and off. Supported subcommands are: ...',
	"name": 'switch',
	"positionals": [{
			"name": "subcommand",
			"metavar": "SUBCOMMAND",
			"help": "Subcommand for switch command.",
			"default": "on",
			"type": str
		},
		{
			"name": "id",
			"metavar": "ID",
			"type": int,
			"help": "ID of the light or group to manipulate.",
			"default": False
		},
	],
	"flags": [{
			"names": ['-d', '--debug'],
			"help": "Add extended output.",
			"required": False,
			"default": False,
			"action": "store_true"
		},
		{
			"names": ['-g', '--group'],
			"help": "Switch group instead of individual light",
			"required": False,
			"default": False,
			"action": "store_true"
		}
	]
}
```
This specification can then be passed to the following functions in arg_tools:
* build_full_parser - Builds a full parser object, useful for manually configuring argparse.
* build_full_subparser - Builds full subparser from specification. Useful for simple, in module-based clilib subcommands
* build_nested_subparsers - Builds nested subparsers from specification. Useful for complex, modules-based clilib subcommands
