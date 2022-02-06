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
